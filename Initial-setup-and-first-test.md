Please execute the following requirements.txt file:

Windows: py -m pip install -r requirements.txt

Unix: python3 -m pip install -r requirements.txt

Under python, you now can execute the following code lines:

```
import CKAN_API_Calls as CK_Calls
import CKAN_API_Helper as CK_helper
```

For testing, please execute the following line:

```
CK_helper.print_all_org_names(ckan_url = 'https://windlab.hlrs.de')
```

If a list of organizations names has been printed to screen, then the code is working.
