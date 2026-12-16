Task 13 – Users and Roles in PostgreSQL

Aim

To create reader, writer, and admin roles in PostgreSQL and grant permissions according to their responsibilities.

Roles Created

1. reader_role
   
   - Can read data using SELECT.
   - Cannot modify existing data.

2. writer_role
   
   - Can read data.
   - Can INSERT, UPDATE, and DELETE records.

3. admin_role
   
   - Has all privileges on existing tables and sequences.
   - Can create objects in the public schema.

Concepts Used

- CREATE ROLE
- GRANT
- ALTER DEFAULT PRIVILEGES
- PostgreSQL role permissions
- Schema privileges

How to Run

1. Open pgAdmin 4.
2. Select the "my_db1" database.
3. Open Query Tool.
4. Run the SQL code from "Task13.sql".
5. Check the created roles using the final SELECT query.

Verification

The final query displays the created roles and their role attributes.

What I Learned

I learned how to create roles in PostgreSQL and assign different permissions to control database access. I also learned how to set default privileges for future tables and sequences.
