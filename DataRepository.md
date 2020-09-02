## DataRepository is the interface of the Storage component used in this project.

### Responsibilities
It's responsibilities are managing and providing access to a database in which to store all LLVM revision related information gathered by the fetcher components.

### Data flow



### Interface
- createRevisionEntry: used for creating a new "revision" database entry from a ParsedGitData object. 

### Related classes