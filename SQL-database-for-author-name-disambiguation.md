# Description
Location: data/wos-disambiguation-data.db
DBtype: SQLite3


# Schema

Create a SQLite database that contains all the information needed for disambiguation:

- name_paper_table
   - name_id
   - paper_id
   - name_paper_id
   - email address
   - affiliation
   - country
   - city
   - organization
   - department

- name table
   - name_id
   - name
   - initials
   - first_name
   - last_name
   - normalized_name
  -  block_id

- block_table
  - block_id
  - normalized_name

- paper_table
   - paper_id
  - grant number
  - journal
  - subject category 
  - other features (optional)

- address_table:
   - UID
   - full_address
   - city
   - country
   - organization
   - department

- citation_table
   - source paper_id
   - target paper_id