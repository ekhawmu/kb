# Resize a VM blocked by the qemu-img prlimit cap (OpenStack Mitaka)

When a cold resize / cold-migrate fails because `qemu-img` gets killed (symptom in
`nova-compute.log`: `qemu-img ... Killed`, or `InvalidDiskInfo: qemu-img failed to execute`),
the usual cause is the **`prlimit --as=1 GiB` address-space cap** that Mitaka wraps around
`qemu-img`. It is too small for a large disk/ephemeral - the qemu-img footprint scales with
the qcow2 *virtual* size (so even a near-empty 250 GB disk trips it, while a 20 GB disk does not).

Fix = raise the cap on the destination compute, pin the resize to that patched host, resize,
then clean up.

Placeholders used below:
- `<COMPUTE>`        = the patched destination compute host
- `<CONTROLLER>`     = nova-api/conductor/scheduler node(s)
- `<NEW_FLAVOR>`     = the target flavor
- `<VM_UUID>`        = the server UUID
- `<BASE_IMAGE_HASH>`= a file under `/var/lib/nova/instances/_base/`

## 0. Load admin credentials
```bash
source <your-openstack-admin-rc>      # admin-scoped creds for the right cloud/region
```

## 1. Patch the qemu-img cap on the destination compute (as root)
```bash
ssh root@<COMPUTE>
grep -A2 QEMU_IMG_LIMITS /usr/lib/python2.7/dist-packages/nova/virt/images.py   # current cap = address_space=1 * units.Gi
cp /usr/lib/python2.7/dist-packages/nova/virt/images.py{,.bak}                  # back up first
sed -i 's/address_space=1 \* units\.Gi/address_space=8 * units.Gi/' /usr/lib/python2.7/dist-packages/nova/virt/images.py   # raise 1GiB -> 8GiB
grep -A2 QEMU_IMG_LIMITS /usr/lib/python2.7/dist-packages/nova/virt/images.py   # confirm it now says 8 * units.Gi
systemctl restart nova-compute                                                  # reload nova-compute (running VMs are NOT disturbed)
systemctl status nova-compute --no-pager | grep Active                          # confirm it came back up
```

### 1b. (optional) prove 8 GiB is enough for the image
```bash
/usr/bin/python -m oslo_concurrency.prlimit --as=8589934592 --cpu=30 -- \
  env LC_ALL=C LANG=C qemu-img info /var/lib/nova/instances/_base/<BASE_IMAGE_HASH>   # qemu-img reads it under 8GiB = good
```

## 2. Check the destination host has capacity
```bash
openstack hypervisor show <COMPUTE> -c vcpus -c vcpus_used -c memory_mb -c memory_mb_used \
  -c free_ram_mb -c local_gb -c local_gb_used -c free_disk_gb -c running_vms   # totals vs used
openstack flavor show <NEW_FLAVOR> -c vcpus -c ram -c disk -c "OS-FLV-EXT-DATA:ephemeral"   # what the flavor needs
```
`free_ram_mb` must exceed the flavor RAM, and `free_disk_gb` must exceed disk + ephemeral.
Mitaka has no Placement, so these resource-tracker numbers ARE what the scheduler's
RamFilter/DiskFilter/CoreFilter check. They are *allocations* (the node's real `free -h`/`df`
usage is lower, because VMs don't use their full reservation).

## 3. Create a tag aggregate with a property (to pin scheduling)
```bash
openstack aggregate create prlimit-fixed                              # new aggregate, NO --zone (don't change the host's AZ)
openstack aggregate set --property prlimit_fixed=true prlimit-fixed   # stamp metadata prlimit_fixed=true
openstack aggregate add host prlimit-fixed <COMPUTE>                  # put the patched host in it
openstack aggregate show prlimit-fixed                               # verify host + property
```

## 4. Pin the flavor with the matching property
```bash
openstack flavor set --property aggregate_instance_extra_specs:prlimit_fixed=true <NEW_FLAVOR>   # flavor may only land on hosts tagged prlimit_fixed=true
openstack flavor show <NEW_FLAVOR> -c properties                                                 # verify the extra_spec is present
```
Requires `AggregateInstanceExtraSpecsFilter` in the scheduler's enabled filters.

## 5. Resize the VM
```bash
openstack server resize --flavor <NEW_FLAVOR> <VM_UUID>                                          # the pin forces it onto <COMPUTE>
openstack server show <VM_UUID> -c status -c "OS-EXT-STS:task_state" -c "OS-EXT-SRV-ATTR:host" -c flavor   # watch resize_migrating -> resize_finish -> VERIFY_RESIZE -> ACTIVE
```
If your cloud auto-confirms, it goes `VERIFY_RESIZE -> ACTIVE` on its own. Otherwise confirm/revert manually:
```bash
openstack server resize confirm <VM_UUID>      # commit the resize
openstack server resize revert  <VM_UUID>      # roll back (only valid while in VERIFY_RESIZE)
```

## 6. Clean up AFTER all resizes - unset the flavor FIRST
```bash
openstack flavor unset --property aggregate_instance_extra_specs:prlimit_fixed <NEW_FLAVOR>   # remove the pin first, else any boot/resize of this flavor hits NoValidHost in the gap
openstack aggregate remove host prlimit-fixed <COMPUTE>                                        # take the host out
openstack aggregate delete prlimit-fixed                                                       # delete the now-empty aggregate
openstack flavor show <NEW_FLAVOR> -c properties                                               # verify properties = {}
```

## Gotchas worth remembering
- **Only large disks hit the cap.** Small VMs (small root, no big ephemeral) resize fine on unpatched hosts - the patch+pin is only needed for big disks/ephemerals.
- **The patch must be loaded:** nova-compute has to be restarted after editing `images.py`.
- **LVM-backed instances can't resize at all:** resize/cold-migrate fail with `Migration is not supported for LVM backed instances`. Check the backend first: `ls /var/lib/nova/instances/<uuid>/` (a qcow2 `disk` file = file-backed) and `lvs | grep <uuid>` (LVs present = LVM-backed).
- **Resize recreates the ephemeral disk BLANK** (data not migrated); the root disk IS preserved. Back up ephemeral data first if it matters.
- **Teardown order matters:** unset the flavor property before emptying/deleting the aggregate.
