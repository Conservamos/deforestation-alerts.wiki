#The Conservamos deforestation alert mechanism

The Conservamos alert mechanism uses geographic information on private protected areas provided by both SERFOR, the forestry service at the Ministry of Agriculture (for conservation and ecotourism concessions) and SERNANP, the service in charge of protected areas at the Ministry of the Environment (for ACPs Privately Protected Areas) in the form of shape files and matches these shape files to University of Maryland data (for technical information see [Hansen et al. 2013](http://science.sciencemag.org/content/342/6160/850.full?ijkey=qi7xw32vGj1mc&keytype=ref&siteid=sci)) hosted by [Global Forest Watch](https://wri-01.cartodb.com/tables/per_umd_alerts/public/map) indicating suspected deforestation. The result is matched to SPDA/Conservamos' own contact database of private conservation stakeholders and alerts with contact information are written into a Google Sheet that Conservamos uses as a todo list of suspected deforestation cases that they work through in collaboration with SPDA's legal team. This Google Sheet is shared with other NGOs working on private conservation in Peru. If you are interested in getting access please get in touch via [email](mailto:christel.scheske@gmail.com).

###On private protected area data

There are two main legal tools for private conservation in Peru: Private protected areas, so called areas de conservacion privadas (ACP), and concessions for ecotourism and conservation. The former are established on privately owned lands the latter are granted by the regional or national government to legal entities such as NGOs, companies or individuals.

This is a map of all private conservation areas in Peru: [CartoDB]()

**ACP data:**
The number of ACPs is continually growing. An updated list of all ACPs can be obtained from the government agency Servicio … SERNANP that is part of the Ministry for the Environment (Ministerio del Ambiente). This Google Spreadsheet holds the same information in machine readable format including a column for an improved index constructed like “ACP” + “-“ + [ACP-number] that we use when working with this data.

A shape file including all areas is available directly from SERNANP:

This Google Drive folder maintained by SPDA contains individual geojsons for each ACP. (or: This repository holds…). File names are the respective indices of each ACP. A map with all of them can be found on the SERNANP website or here: (CartoDB link).

SPDA helps keep these areas updated in the [WDPA database](), which in turn is part of the [Global Forest Watch map]().

(The SPDA's Conservamos initiative helps private protected area owners with their outreach to volunteers and tourists. It therefore maintains a contact database for ACPs. If you are interested in this database please get in touch at [email]().

**Concession data:**
Data on conservation concessions in Peru is a bit more messy than data on ACPs since several bodies are involved in their administration and supervision: Regional governments, SERFOR and OSINFOR.

Both SERFOR and OSINFOR assemble all conservation data, publishes its own map with concessions that does not include ecotourism and conservation yet and also provides it to the Global Forest Watch platform. It is not open data yet.

SPDA’s Conservamos initiative works on a beta version of a contact database for conservation and ecotourism concessions. If you are interested in this database please get in touch at [email]().

###On our contact database



###Tech

The script used is written in Python (2.7). It makes use of the Google Drive API in its [v2](https://developers.google.com/api-client-library/python/guide/aaa_client_secrets) and writes to a Google Sheet with the help of [GSpread](https://github.com/burnash/gspread). Geographical operations, transformations and indexation are performed with Fiona, Shapely and Rtree

In order to run the script on your machine you may need to install a number of additional dependencies. You will also need to create your own OAuth 2.0 credentials, download the 'clients-secret.json'-file that the Google API's web interface will generate for you when you create credentials . The file contains the client ID, client secret, and other OAuth 2.0 parameters. More detail on this can be found [here](). Make sure not to expose this file to anybody, that also probably means including it in .gitignore so that you do not accidentally share the file when pushing to Github. You can also just store it in the folder you normally use for private keys. As soon as you're set with this file, make sure to change the file's origin in the alert script. 

###Lessons learnt 
- The tech is rarely the main problem for people in the field. It's rather about the resources around the tech and the interface. 
- Data collection: Collect extensively before you start cleaning, the more data you collect upfront the better becomes your data wrangling strategy and your data. Some time in this project was spent repairing and assembling geographical data, later more complete sources were found. Spend some time interviewing officials and other stakeholders in order to understand what data may be out there and what your strategy is in obtaining it and cleaning it. 
- Think up sustainable solutions from the start, e.g. ask people whether they can give you this data in regular intervals? Can they share it automatically with you? Can they update a Google Sheet whenever they work with it? Make the pie bigger. Often people want something in return for data, think about what you might be able to bring to the table.
- Plan for tech expenditure, don't expect to get all the tools for free just because you're an NGO.
- Data projections are friction. If you aren't a surveyor and don't actually have centimeter-accuracy data, using projections adds friction for users: instead of simply downloading and using data, they need to determine the projection - sometimes manually - and occasionally even need to load in new projection definitions in order to use it. And they usually, off the bat, just convert it to EPSG:4326. So, the take-home lesson of data projections is that they're useful for extremely-high precision datasets. But such data is rare, and usually the [GeoJSON default of EPSG:4326](http://www.macwright.org/2015/03/23/geojson-second-bite.html) is a better choice for sharing and storing data.

###Future versions

In future iterations we will start clustering alerts, send out automated text messages (as soon as we have a reasonable amount of cell phone numbers in our contact base) and work on front-ends for ground-truthing that could feed back into different scientific data products.