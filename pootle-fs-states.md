| state              | store            | file             | storefs            | possible actions |
|--------------------|------------------|------------------|--------------------|------------------|
| conflict           | changed          | changed          | exists             |                  |
| conflict_untracked | new              | new              | missing            |                  |
| pootle_ahead       | changed          | unchanged        | exists             |                  |
| pootle_untracked   | new              | missing          | missing            |                  |
| pootle_staged      | new              | missing          | exists             |                  |
| pootle_removed     | removed          | unchanged (any?) | exists             |                  |
| fs_staged          | missing          | new              | exists             |                  |
| fs_ahead           | unchanged        | changed          | exists             |                  |
| fs_untracked       | missing          | new              | missing            |                  |
| fs_removed         | unchanged (any?) | removed          | exists             |                  |
|                    |                  |                  |                    |                  |
| merge_pootle_wins  | changed          | changed          | pootle_wins        |                  |
| merge_fs_wins      | changed          | changed          | fs_wins            |                  |
| to_remove          | any              | any              | staged_for_removal |                  |