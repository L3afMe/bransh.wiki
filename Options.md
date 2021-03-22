# Options

Options are stored in local variables which are set with the `set` command.
To set environment variables, prefix the name with `ENV:`

### Prompt

|  Option Name   |     Description     |   Type   |   Default   |
| -------------- | ------------------- | -------- | ----------- |
| `PROMPT`       | Prompt format       | `String` | `"{WD} \|"` |
| `P_HOME_TRUNC` | Truncate home       | `Bool`   | `True`      |
| `P_HOME_CHAR`  | Home char           | `String` | `"~"`       |
| `P_DIR_TRUNC`  | Truncate dir length | `Bool`   | `True`      |
| `P_DIR_CHAR`   | Dir char            | `Bool`   | `"…"`       |

#### Prompt variables

|   Value  |   Example    |
| -------- | ------------ |
| `{WD}`   | `/usr/bin`   |
| `{HOST}` | `l3af-arch`  |
| `{USER}` | `l3af`       |
| `{OS}`   | `Arch Linux` |