Cashing was implemented using **SharedPreferences**.
I use caching in DATA module. When we need to get some data we use repository.
We try to get it from cache and if cache is empty we send a request to server and save data in cache.

`emit(getFromMemory() ?: getFromDisk() ?: getFromNetwork())`

Example of saving data in cache:

`
private fun getFromDisk(): UserEntity? {                                                                         
        val data = userDiskSource.data;                                                                         
        userMemorySource.data = userDiskSource.data?.toMemory()                                                                         
    }                                                                         
`

I save in cache:
- id, email, firstName and others
- JWT token
- user settings
