### Names on organizations

One can use the following code line to get a list of all the organizations:

```
CK_helper.print_all_org_names(ckan_url = 'https://windlab.hlrs.de')
```
This should display a list of all organisations, such as university names, company names as part of the Flow and other projects.

### List of all titles and IDs

One can use the following code lines to get a list of all data sets in the WindLap with the corresponding IDs, which might be needed at a later stage:
```
dataset_ids, dataset_title = CK_helper.get_dataset_all_id(ckan_url = 'https://windlab.hlrs.de')

for ii in range(len(dataset_title)):
 	print(str(ii) + ': ' , dataset_title[ii] + ': ' + dataset_ids[ii]) 
```
A list of all data set titles and their unique id will be listed to screen.
