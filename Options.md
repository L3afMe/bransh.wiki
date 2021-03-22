# Options

Options are stored in local variables which are set with the `set` command.
To set environment variables, prefix the name with `ENV:`

### Prompt

|  Option Name   |     Description     |    Type   |   Default   |
| -------------- | ------------------- | --------- | ----------- |
| `PROMPT`       | Prompt format       | `String`  | `"{WD} \|"` |
| `P_HOME_TRUNC` | Truncate home       | `Bool`    | `true`      |
| `P_HOME_CHAR`  | Home char           | `String`  | `"~"`       |
| `P_DIR_TRUNC`  | Truncate dir length | `Integer` | `2`         |
| `P_DIR_CHAR`   | Dir char            | `Bool`    | `"…"`       |

#### Prompt variables

|   Value  |   Example    |
| -------- | ------------ |
| `{WD}`   | `/usr/bin`   |
| `{HOST}` | `l3af-arch`  |
| `{USER}` | `l3af`       |
| `{OS}`   | `Arch Linux` |

### Misc

|     Option Name    |              Description              |    Type   |   Default   |
| ------------------ | ------------------------------------- | --------- | ----------- |
| `SYN_HIGHLIGHTING` | Enable CLI highlighting (can be slow) | `Bool`    | `true`      |