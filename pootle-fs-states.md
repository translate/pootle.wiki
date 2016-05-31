| state name         | pootle    | fs        | storefs     |
|--------------------|-----------|-----------|-------------|
| conflict           | changed   | changed   | yes         |
| conflict_untracked | new       | new       | no          |
| pootle_ahead       | changed   | unchanged | yes         |
| pootle_untracked   | new       | no        | no          |
| pootle_staged      | new       | no        | yes         |
| pootle_removed     | removed   | unchanged | yes         |
| fs_staged          | no        | new       | yes         |
| fs_ahead           | unchanged | changed   | yes         |
| fs_untracked       | no        | new       | no          |
| fs_removed         | unchanged | removed   | yes         |
| merge_pootle_wins  | changed   | changed   | pootle_wins |
| merge_fs_wins      | changed   | changed   | fs_wins     |
| remove             |           |           |             |