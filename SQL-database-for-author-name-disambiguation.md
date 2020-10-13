# Description
- LeidenDisambiguation.py creates a subfolder inside the prescribed working directory. In the subfolder, the blocked data are stored as a SQL database with the following tables. 
- DBtype: SQLite3


# Schema

## block_table
| cid |      name       | type | notnull | dflt_value | pk |
|-----|-----------------|------|---------|------------|----|
| 0   | normalized_name | TEXT | 0       |            | 0  |
| 1   | block_id        | TEXT | 0       |            | 0  |

## citation_table
| cid |  name  | type | notnull | dflt_value | pk |
|-----|--------|------|---------|------------|----|
| 0   | source | TEXT | 0       |            | 0  |
| 1   | target | TEXT | 0       |            | 0  |

## grant_table
| cid |   name   | type | notnull | dflt_value | pk |
|-----|----------|------|---------|------------|----|
| 0   | grant_id | TEXT | 0       |            | 0  |
| 1   | paper_id | TEXT | 0       |            | 0  |

## name_paper_table
| cid |     name      |  type   | notnull | dflt_value | pk |
|-----|---------------|---------|---------|------------|----|
| 0   | name_id       | TEXT    | 0       |            | 0  |
| 1   | paper_id      | TEXT    | 0       |            | 0  |
| 2   | email_address | TEXT    | 0       |            | 0  |
| 3   | _addr_no      | TEXT    | 0       |            | 0  |
| 4   | _seq_no       | INTEGER | 0       |            | 0  |
| 5   | name_paper_id | TEXT    | 0       |            | 0  |
| 6   | short_name_id | TEXT    | 0       |            | 0  |
| 7   | block_id      | TEXT    | 0       |            | 0  |

## name_paper_address
| cid |     name      |  type   | notnull | dflt_value | pk |
|-----|---------------|---------|---------|------------|----|
| 0   | name_paper_id | TEXT    | 0       |            | 0  |
| 1   | full_address  | TEXT    | 0       |            | 0  |
| 2   | city          | TEXT    | 0       |            | 0  |
| 3   | country       | TEXT    | 0       |            | 0  |
| 4   | organization  | TEXT    | 0       |            | 0  |
| 5   | department    | TEXT    | 0       |            | 0  |
| 6   | _addr_no      | INTEGER | 0       |            | 0  |
| 7   | paper_id      | TEXT    | 0       |            | 0  |

## name_table
| cid |      name       | type | notnull | dflt_value | pk |
|-----|-----------------|------|---------|------------|----|
| 0   | name            | TEXT | 0       |            | 0  |
| 1   | initials        | TEXT | 0       |            | 0  |
| 2   | first_name      | TEXT | 0       |            | 0  |
| 3   | last_name       | TEXT | 0       |            | 0  |
| 4   | normalized_name | TEXT | 0       |            | 0  |
| 5   | block_id        | TEXT | 0       |            | 0  |
| 6   | name_id         | TEXT | 0       |            | 0  |
| 7   | short_name      | TEXT | 0       |            | 0  |
| 8   | short_name_id   | TEXT | 0       |            | 0  |

## paper_address
| cid |     name     |  type   | notnull | dflt_value | pk |
|-----|--------------|---------|---------|------------|----|
| 0   | full_address | TEXT    | 0       |            | 0  |
| 1   | city         | TEXT    | 0       |            | 0  |
| 2   | country      | TEXT    | 0       |            | 0  |
| 3   | organization | TEXT    | 0       |            | 0  |
| 4   | department   | TEXT    | 0       |            | 0  |
| 5   | _addr_no     | INTEGER | 0       |            | 0  |
| 6   | paper_id     | TEXT    | 0       |            | 0  |

## paper_table
| cid |    name    |  type   | notnull | dflt_value | pk |
|-----|------------|---------|---------|------------|----|
| 0   | paper_id   | TEXT    | 0       |            | 0  |
| 1   | journal    | TEXT    | 0       |            | 0  |
| 2   | title      | TEXT    | 0       |            | 0  |
| 3   | source_iso | TEXT    | 0       |            | 0  |
| 4   | pub_year   | INTEGER | 0       |            | 0  |

## Working memo
sqlite> .header on
sqlite> .mode column
sqlite> .mode markdown
sqlite> pragma table_info('name_table');