> Content file is defined with front-matter `json` format

```json
---json
{
    //default fields at order
    "slug" : "xxx",   
    "title" : "xxx",
    "layout" : "",   
    "category" : "",  
    "tag" : [],   
    "date" : "create-of-time",    
    
    //page defined fields
    
}
---
```

### Always show fields
- slug
- date

### Always hide fields
- "layout", could be changed at Config Editor

### Show toggle fields
- category  
- tag 
- _content__
- other fields

### Config Editor
> fields showed on Form Editor based on the Config json file. 
- show properties on List Fields
  - displayName
  - name
  - type
  - hidden (if = true)





