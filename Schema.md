![](https://res.cloudinary.com/dzjkwepju/image/upload/v1637015106/Styckr/Screenshot_2021-11-15_161501_einols.png)

```js
Table users {
  id int [pk, increment]
  userName varchar [not null]
  email varchar [not null]
  hashedPassword varchar [not null]
  created_at timestamp
  updatedAt timestamp
}


Table notes {
  id int [pk, increment, not null]
  userId int [ref: > users.id]
  notebookId int [ref: > notebook.id]
  title varchar [not null]
  content text 
  created_at timestamp
  updatedAt timestamp
}

Table notebook {
  id int [pk, increment]
  userId int [ref: > users.id]
  title varchar [not null]
  created_at timestamp
  updatedAt timestamp
}

Table tags {
  id int [pk, increment]
  noteId int [ref: > notes.id]
  tag varchar
  created_at timestamp
  updatedAt timestamp
}
```