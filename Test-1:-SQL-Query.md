SELECT a.display_name as "Contact display name", 
a.organization_name as "Employer organization name", 
count(c.status_id) as "Number of cases" 
FROM civicrm_contact a, civicrm_case_contact b, civicrm_case c  where a.contact_type="Individual" 
AND a.id=b.contact_id
AND b.case_id=c.id
AND c.status_id=1
GROUP By a.display_name