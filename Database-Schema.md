## Users

---

| Column Name      | Data Type |
| :-----------     | :-------: | 
| id               | integer   | 
| username         | varchar   |  
| email            | varchar   |
| hashedPassword   | varchar   |

## Notebooks 

| Column Name      | integer   |
| :-----------     | :-------: | 
| id               | integer   |
| userId           | integer   |
| noteId           | integer   |
| name             | varchar   |
| createdAt (bonus)| varchar   |

## Notes

| Column Name      | Data Type  |
| :-----------     | :-------:  |
| id               | integer    |
| notebookId       | integer    |
| userId           | integer    |
| heading          | varchar    |
| description      | varchar    |
| createdAt (bonus)| varchar    |