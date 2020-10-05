# Description
- LeidenDisambiguation.py creates a subfolder inside the prescribed working directory. In the subfolder, the blocked data are stored as a SQL database with the following tables. 
- DBtype: SQLite3


# Schema

### name_table

| cid |      name       |  type   | notnull | dflt_value | pk |
|-----|-----------------|---------|---------|------------|----|
| 0   | name            | TEXT    | 0       |            | 0  |
| 1   | initials        | TEXT    | 0       |            | 0  |
| 2   | first_name      | TEXT    | 0       |            | 0  |
| 3   | last_name       | TEXT    | 0       |            | 0  |
| 4   | normalized_name | TEXT    | 0       |            | 0  |
| 5   | block_id        | INTEGER | 0       |            | 0  |
| 6   | name_id         | INTEGER | 0       |            | 0  |
| 7   | short_name      | TEXT    | 0       |            | 0  |
| 8   | short_name_id   | INTEGER | 0       |            | 0  |

### name_paper_table
| cid |     name      |  type   | notnull | dflt_value | pk |
|-----|---------------|---------|---------|------------|----|
| 0   | name_id       | INTEGER | 0       |            | 0  |
| 1   | paper_id      | TEXT    | 0       |            | 0  |
| 2   | email_address | TEXT    | 0       |            | 0  |
| 3   | _addr_no      | TEXT    | 0       |            | 0  |
| 4   | name_paper_id | INTEGER | 0       |            | 0  |
| 5   | short_name_id | INTEGER | 0       |            | 0  |
| 6   | block_id      | INTEGER | 0       |            | 0  |

### block_table
| cid |      name       |  type   | notnull | dflt_value | pk |
|-----|-----------------|---------|---------|------------|----|
| 0   | normalized_name | TEXT    | 0       |            | 0  |
| 1   | block_id        | INTEGER | 0       |            | 0  |

### paper_table
| cid |     name     |  type   | notnull | dflt_value | pk |
|-----|--------------|---------|---------|------------|----|
| 0   | journal      | TEXT    | 0       |            | 0  |
| 1   | title        | TEXT    | 0       |            | 0  |
| 2   | source_iso   | TEXT    | 0       |            | 0  |
| 3   | pub_year     | INTEGER | 0       |            | 0  |
| 4   | grant_number | TEXT    | 0       |            | 0  |
| 5   | paper_id     | TEXT    | 0       |            | 0  |

### name_paper_address_table (address table associated with authors)
| cid |     name      |  type   | notnull | dflt_value | pk |
|-----|---------------|---------|---------|------------|----|
| 0   | name_paper_id | INTEGER | 0       |            | 0  |
| 1   | paper_id      | TEXT    | 0       |            | 0  |
| 2   | _addr_no      | INTEGER | 0       |            | 0  |
| 3   | full_address  | TEXT    | 0       |            | 0  |
| 4   | city          | TEXT    | 0       |            | 0  |
| 5   | country       | TEXT    | 0       |            | 0  |
| 6   | organization  | TEXT    | 0       |            | 0  |
| 7   | department    | TEXT    | 0       |            | 0  |

### paper_address_table (address table not associated with authors):
| cid |     name     | type | notnull | dflt_value | pk |
|-----|--------------|------|---------|------------|----|
| 0   | paper_id     | TEXT | 0       |            | 0  |
| 1   | full_address | TEXT | 0       |            | 0  |
| 2   | city         | TEXT | 0       |            | 0  |
| 3   | country      | TEXT | 0       |            | 0  |
| 4   | organization | TEXT | 0       |            | 0  |
| 5   | department   | TEXT | 0       |            | 0  |
| 6   | _addr_no     | REAL | 0       |            | 0  |

### citation_table
| cid |  name  | type | notnull | dflt_value | pk |
|-----|--------|------|---------|------------|----|
| 0   | source | TEXT | 0       |            | 0  |
| 1   | target | TEXT | 0       |            | 0  |

### grant_table
| cid |  name  | type | notnull | dflt_value | pk |
|-----|--------|------|---------|------------|----|
| 0   | grant_id | TEXT | 0       |            | 0  |
| 1   | paper_id | TEXT | 0       |            | 0  |

## Working memo
sqlite> .header on
sqlite> .mode column
sqlite> .mode markdown
sqlite> pragma table_info('name_table');