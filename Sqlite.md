# Design Decisions

1. Using integer as PK for entities allow for more efficient database operations, but that is not possible as this app requires [syncing between databases with occasionally connected apps](https://stackoverflow.com/a/404057/8828382).

1. One possible way to design `Done*` is to create an abstract class `IDone` with implementing classes `DoneImage` & `DoneIssueIssue`. These classes are [join entity types](https://docs.microsoft.com/en-us/ef/core/modeling/relationships?tabs=fluent-api%2Cfluent-api-simple-key%2Csimple-key#many-to-many), referencing `Image` and `DoneIssue` correspondingly, and referencing `Done`.

    However, this implementation is slow as it uses multiple joins; retrieving negligible data from the database takes about 1050ms, while the denormalized version only takes 650ms.

1. The denormalized implementation (using JSON) teaches `Image` and `DoneIssue` to implement `IDone`. Apart from having better performance, the code is also simpler to read as there's lesser joins.

1. For performance reasons, `Image` and `Task`, `DoneImage` and `DoneTask` are persisted in a denormalized manner (using JSON) as well. Both `Task` & `DoneTask` overrides `Equals` and `GetHashCode` to determine if the values have been [modified](https://github.com/Zhiyuan-Amos/couple-management/blob/master/Client/Data/AppDbContext.cs#L48-L51).
