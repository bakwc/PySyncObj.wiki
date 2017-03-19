## Steps
Here is the steps required for zero-deployment:
* Add new methods and mark them with versioned replicated decorator (`@replicated(ver=newVer)`) instead of a regular one (`@replicated`). newVer - version of your code. By default all `@replicated` methods have version `0`. So if it's your first update - your version should be `1`.
* If your data structures have any changes - write a migration procedure and set it to `config.onCodeVersionChanged`. Your migration procedure shouldn't be very heavy. Use it only for cases when changes are light-weighted or there is no other way to perform migration. Sometimes better solution will be to support old and new structures in your methods instead.
* If you have any changes in existing functions behaviour - support previous version behaviour. You can get current version with `getCodeVersion`. You can remove old behaviour as soon as you switch a cluster to a new version.
* Deploy a new version of code to all cluster nodes one by one (upload code to `node1`, restart `node1`, wait for `node1` up, go to next node).
* Set new version with [syncobj_admin](https://github.com/bakwc/PySyncObj/wiki/syncobj_admin) utility: `syncobj_admin -set_version newVer`.
## Example
For example, you have a simple key-value storage:
```python
class KVStorage(SyncObj):
    def __init__(self, selfAddress, partnerAddrs):
        super(KVStorage, self).__init__(selfAddress, partnerAddrs)
        self.__data = {}

    @replicated
    def set(self, key, value):
        self.__data[key] = value

    def get(self, key):
        return self.__data.get(key, None)
```
In next version you decided to add ability to remove items. The structure will be the same, no old method behaviour modification required. So you just add another function and mark it with new version:
```python
class KVStorage(SyncObj):
    def __init__(self, selfAddress, partnerAddrs):
        super(KVStorage, self).__init__(selfAddress, partnerAddrs)
        self.__data = {}

    @replicated
    def set(self, key, value):
        self.__data[key] = value

    @replicated(ver=1)
    def pop(self, key):
        self.__data.pop(key, None)

    def get(self, key):
        return self.__data.get(key, None)
```
Now you decided to add revisions (versions) for all of your keys. There is two possibilities - with data migration or without it. We will start with a version with migration:
