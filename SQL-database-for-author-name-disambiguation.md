# Description
- Location: data/wos-disambiguation-data.db
- DBtype: SQLite3


# Schema

- name_paper_table
   - name_id
   - paper_id
   - name_paper_id
   - email address
   - normalized_name
   - block_id

- name table
   - name_id
   - name
   - initials
   - first_name
   - last_name
   - normalized_name
   - short_name ({last_name}_{initial of firstname})
   - short_name_id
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
   - paper_id
   - full_address
   - city
   - country
   - organization
   - department

- citation_table
   - source paper_id
   - target paper_id