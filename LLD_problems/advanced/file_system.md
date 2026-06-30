# File System

## Requirements

- Hierarchical directory structure (tree)
- File and directory operations: create, delete, rename, move, list, search
- File metadata: name, size, type, permissions, timestamps (created, modified, accessed)
- Permissions: read, write, execute for owner/group/others (Unix-style)
- Path resolution: absolute and relative paths, . and .., symbolic links
- File types: regular file, directory, symbolic link
- Disk usage calculation (recursive size of directory)
- Search files by name, extension, size range, modified date
- Basic file content — read/write at byte level (not full DB)
- Extensibility: support for virtual filesystem layers (in-memory, disk, cloud)

## Core Classes

```
FileSystem
 ├── root: Directory
 ├── currentWorkingDirectory: Directory
 ├── openFileTable: Map<FileDescriptor, File>
 └── permissionValidator: PermissionValidator

FSEntry (abstract)
 ├── name: String
 ├── parent: Directory (nullable)
 ├── owner: String
 ├── group: String
 ├── permissions: Permissions
 ├── createdTime: long
 ├── modifiedTime: long
 ├── accessedTime: long
 ├── getPath(): String
 ├── getSize(): long
 ├── delete(): boolean
 └── rename(newName): boolean

File extends FSEntry
 ├── content: byte[]
 ├── size: long (derived from content.length)
 ├── read(offset, length): byte[]
 ├── write(offset, data): void
 ├── append(data): void
 └── truncate(): void

Directory extends FSEntry
 ├── entries: Map<String, FSEntry>
 ├── mkdir(name): Directory
 ├── createFile(name): File
 ├── getChild(name): FSEntry (nullable)
 ├── listEntries(): List<FSEntry>
 ├── deleteChild(name): boolean
 ├── moveChild(name, targetDir): boolean
 └── getSize(): long  (recursive sum of all children)

SymLink extends FSEntry
 ├── target: String (path)
 ├── getRealEntry(): FSEntry (resolved with cycle detection)
 └── isBroken(): boolean

Permissions
 ├── ownerRead, ownerWrite, ownerExecute: boolean
 ├── groupRead, groupWrite, groupExecute: boolean
 ├── otherRead, otherWrite, otherExecute: boolean
 └── canAccess(user, accessType): boolean

PathResolver
 ├── resolve(relativePath, cwd): FSEntry
 │   └── Splits path, resolves . and .., follows symlinks
 └── isAbsolute(path): boolean

FileDescriptor
 ├── id: int
 ├── file: File
 ├── position: long (current seek position)
 ├── mode: AccessMode (read, write, append)
 └── isOpen: boolean

SearchService
 ├── search(root, criteria): List<FSEntry
 │   └── DFS/BFS with filter
 └── searchByExtension(dir, ext): List<File

SearchCriteria
 ├── namePattern: String (glob: "*.txt", "doc?")
 ├── minSize: long (nullable)
 ├── maxSize: long (nullable)
 ├── modifiedAfter: DateTime (nullable)
 ├── modifiedBefore: DateTime (nullable)
 └── type: EntryType (file, directory, symlink)

DiskUsageCalculator
 ├── du(entry): DiskUsage
 │   └── Recursive for directories
 └── formatSize(bytes): String (KB, MB, GB)
```

## Key Design Decisions

- Composite pattern: FSEntry base type, File and Directory as leaf and composite
- Path resolution handles `.`, `..`, empty segments, trailing slashes, symlinks with cycle detection
- Permissions checked at every operation (permission validator as a service)
- Symlinks store path string, resolved lazily with visited-set to prevent infinite loops
- Open file table tracks open file descriptors; supports concurrent reads
- Search traverses tree with visitor pattern or recursive filter
- Disk usage computed recursively with memoization (invalidated on modification)
- In-memory implementation can be backed by a NIO FileChannel for real disk I/O

## Edge Cases

- Symlink cycle (`a -> b -> a`) → path resolver detects cycle (visited set), returns error
- Delete non-empty directory → recursive delete or throw error (configurable)
- Rename across directories → move operation: unlink from old parent, link to new parent
- File path exceeds max length → OS-specific limit; enforce in PathResolver
- Open file deleted → file remains accessible until all FDs closed (Unix behavior)
- Concurrent write to same file → last write wins or lock-based (configurable)
- Directory already exists → throw `FileAlreadyExistsException`
- Permission denied → throw `AccessDeniedException`
- Very deep directory tree → recursive operations may stack overflow; use iterative stack for production
- `.` and `..` in symlink target → resolve relative to symlink location, not current dir
