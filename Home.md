#The Conservamos deforestation alert mechanism


The mechanism works as follows: It uses geographic information on private protected areas provided by both SERFOR, the , at the Ministry of Agriculture (for conservation and ecotourism concessions) and SERNANP, the , at the Ministry of the Environment (for ACPs Privately Protected Areas ) in the form of shape files and matches these shape files to the FORMA data product indicating suspected deforestation. The result is matched to SPDA's own contact database of stakeholders in private conservation and alerts with contact information are written into a Google Sheet that Conservamos uses as a todo list of suspected deforestation cases that they work through in collaboration with SPDA's legal team.

The result is also projected on a CartoDB map that allows staff to navigate to suspected deforestation cases, check existing satellite imagery and potentially buy high-resolution imagery from Digital Globe enabled by a forthcoming [CartoDB feature]()

###On the FORMA alert

###On private protected area data

###On our contact database

###Tech

The core logic of the system is written in Python (2.7). It makes use of the Google Drive API in its [v2]() and writes to a Google Sheet with the help of [Gdata](). Geographical operations and transformations are performed with Fiona and Shapely. It also needs XYZ to be installed. Run the requirements.txt doc with ... in order to install all dependencies.

Documentation for the [Python Client for the Google Drive API](https://developers.google.com/api-client-library/python/guide/aaa_client_secrets)

You need to create your own OAuth 2.0 credentials, download the 'clients-secret.json'-file that the Google API's web interface will generate for you when you create credentials . The file contains the client ID, client secret, and other OAuth 2.0 parameters. More detail on this can be found [here](). Make sure not to expose this file to anybody, that also probably means including it in .gitignore so that you do not accidentally share the file when pushing to Github. You can also just store it in the folder you normally use for private keys. As soon as you're set with this file, make sure to change the files origin in the alert script. 

###Lessons learnt
Read this doc before you jump into a similar project. 
- The tech is rarely the main problem for people in the field. It's rather about the resources around the tech.
- Keep the scope small
- Data hustling: Hustle before you wrangle, the more data you collect upfront the better becomes your data wrangling strategy and your data. Some time in this project was spent repairing and assembling geographical data, later more complete sources were found. Spend some time interviewing officials and other stakeholders in order to understand what data may be out there and what your strategy is in obtaining it and cleaning it. 
- Data sharing and documentation is key: data cleaning is being done over and over again, a long process is repeated every time when documentation to data is missing
- Make use of tools that people already use (Geojson.io)
- Think up sustainable solutions from the start, e.g. ask people whether they can give you this data in regular intervals? can you share it automatically with me? can you update this Google Sheet whenever you work with it?
- Make the pie bigger. Often people want something in return (e.g. for data), think about what you might be able to bring to the table
- Plan for tech expenditure, don't expect to get all the tools for free just because you're an NGO
- Data projections are friction. If you aren't a surveyor and don't actually have centimeter-accuracy data, using projections adds friction for users: instead of simply downloading and using data, they need to determine the projection - sometimes manually - and occasionally even need to load in new projection definitions in order to use it. And they usually, off the bat, just convert it to EPSG:4326.

So, the take-home lesson of data projections is that they're useful for extremely-high precision datasets. But such data is rare, and usually the GeoJSON default of EPSG:4326 is a better choice for sharing and storing data.

http://www.macwright.org/2015/03/23/geojson-second-bite.html

###Future versions

In future iterations we hope to be able to (1) pull different types of alert data (such as FORMA and Terra-I) directly from the Global Forest Watch API and (2) send out automated text messages (as soon as we have enough cell phone numbers).

---

This project was financed by a Global Forest Watch Small Grant. We thank for WRIs grateful non-financial and financial support. We also thank CartoDB for making their awesome technology available to us at a lower cost.

The project's license is ... If you would like to build something similar for your organization, if you are a researcher who needs similar data or if you want to get involved please contact ....