## News
### news/getMainNews

`{
     "Type" : ..
     "Items" : 
     [{
          "PostedDate" :..,
          "Title" :...,
          "Text" :...
     }]
}`

## About
### about/getProfile

`{
     "Type" : ...,
     "Items" :
     [{
          "Name" : ...,
          "AboutText" : ...,
          "ProfilePicture" : ...
     }]
}`

## Portfolio
### portfolio/items

Obtains an array of portfolio items. Each portfolio item has an array of links to external resources.

`[{"Title" : ..., "Text" : ..., "Image" : ..., "Links" : [{ "url" : ..., "Icon" : ... }]}]`

## Resume
### resume/data

Obtains all the data required to construct the main resume

`
{  
   "Name":"Serguei Fedorov",
   "Phone":"773 517 8833",
   "Email":"me@sergueifedorov.com",
   "Address":"1332 West Barry Chicago IL 60657",
   "Education":[{
         "Description":...,
         "GPA": ...,
         "DegreeType": ...,
         "University": ...,
         "StartDate": ...,
         "EndDate": ...
    }],
    "TechnicalSkills":[  
      {  
         "Title": ...,
         "Items":[  
            ...,
         ]
      },`
