
![Screenshot_2023-05-08_at_12.35.06](uploads/ef1f5d9e043a92683c159b3fd8e1d145/Screenshot_2023-05-08_at_12.35.06.png)

There are three main tables that provide the basis for many of the other table and linking tables in this ER-diagram: 
- Items
- Fridge
- Users <br>
These three provide foreign keys for many of the other tables and as such stand at the core of this model. 
Recipes could also be considered another major table as it consists of several subtables and linking tables.  
<br>

The solid and dotted lines between tables defines whether the relationship is identifying or non-identifying. In other words whether the entity can be uniquely identified without a parent entity(Non-identifying).
- Solid line - Identifying 
- Dotted line - Non-identifying 
<br>

1: one <br>
1..*: one to many