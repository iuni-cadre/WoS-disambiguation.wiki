
# Definition

Entity = (UID, _seq_no): (root.UID, root.addrss_name[].names.name[]._seq_no)

Field = (field name)

# Entity attributes
- *email*: root.addrss_name[].names.name[].email_addr
- *initials*: created from first name and last name
- *first_name*: root.addrss_name[].names.name[].first_name
- *last_name*: root.addrss_name[].names.name[].last_name
- *city*: root.addrss_name[].address_spec.city
- *city_organization_suborganization*: root.addrss_name[].address_spec.city_root.addrss_name[].address_spec.organization_root.addrss_name[_pref=True].address_spec.suborganizations[_pref=True]
- *co-authors*
- *grant number*
- *subject category*
- *journal*

# Pairwise entity attributes
- self-citations
- bib-coupling
- co-citations
