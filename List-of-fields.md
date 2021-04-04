
# Definition

Entity = (UID, _seq_no): (root.UID, root.addrss_name[].names.name[]._seq_no)

Field = (field name)

# Entity attributes
- **email**: root.addrss_name[].names.name[].email_addr
- **initials**: created from first name and last name
- **first_name**: root.addrss_name[].names.name[].first_name
- **last_name**: root.addrss_name[].names.name[].last_name
- **country**: root.address_name[].address_spec.country
- **city**: root.addrss_name[].address_spec.city
- **city_organization_suborganization**: root.addrss_name[].address_spec.city_root.addrss_name[].address_spec.organization_root.addrss_name[_pref=True].address_spec.suborganizations[_pref=True]
- **co-authors**: root.addrss_name[].names.name[].first_name_root.addrss_name[].names.name[].last_name
- **grant number**: root.grant.grand_ids[].grand_id
- **subject category**: retrieved from the WoS subject category
- **journal** root.titles.title[_type = "Journal"]._VALUE

# Pairwise entity attributes
- self-citations
- bib-coupling
- co-citations
