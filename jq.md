1. format file
```
cat myfile.json | jq
```

2. Get node value 
```
cat myfile.json |jq '.users[0].gma_contact_overview'
```