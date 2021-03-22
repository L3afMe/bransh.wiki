# Options

Options can be set with
```
set <option> <value>
```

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