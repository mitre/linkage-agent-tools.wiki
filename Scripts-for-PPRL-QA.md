This page describes the QA scripts that are included in the linkage-agent-tools repository.

## Terminology

 - **run result** refers to a single “match” as the result of running a single anonlink project. These contain one row number from each system that matched, and they get aggregated together by our linkage-agent-tools. There are 3 run results below.
 - **match group** refers to the entire thing, containing a set of run results and the aggregate of the row numbers from those match groups, grouped by site. One match group conceptually represents one individual, and turns into one LINKID. (Note that not all LINKIDs will have associated match groups – if a row from one system doesn’t match any others in the process, it will get its own LINKID but not be referenced in any match groups)
 
 ```
{
  "site_c": [518],
  "site_d": [317],
  "site_e": [499, 732],
  "run_results": [
    {
      "site_c": 518,
      "site_d": 317,
      "project": "name-sex-dob-phone"
    },
    {
      "site_c": 518,
      "site_d": 317,
      "site_e": 499,
      "project": "name-sex-dob-zip"
    },
    {
      "site_d": 317,
      "site_e": 732,
      "project": "name-sex-dob-parents"
    }
  ]
}
```

# The Scripts

## project_matching_freq.js 

#### Script
```
db.getCollection('match_groups').aggregate([{
  $unwind: "$run_results"
  },
  { 
   $group: {
     _id:'$run_results.project',
     total: { $sum: 1 }
   }
}])
```

#### Sample Output

```
{ "_id" : "name-sex-dob-parents", "total" : 2434 }
{ "_id" : "name-sex-dob-addr", "total" : 1989 }
{ "_id" : "name-sex-dob-zip", "total" : 2519 }
{ "_id" : "name-sex-dob-phone", "total" : 2016 }
```

#### Interpreting the Results
project_matching_freq tells us the total number of run results by project, across all match groups.





## freqs_of_matching_projs.js 

#### Script
```
db.getCollection('match_groups').aggregate([{ 
   $group: {
     _id: { $size: '$run_results' },
     total: { $sum: 1 },
   }
}])
```

#### Sample Output

```
{ "_id" : 1, "total" : 3927 }
{ "_id" : 2, "total" : 1519 }
{ "_id" : 3, "total" : 1381 }
{ "_id" : 4, "total" : 18086 }
{ "_id" : 5, "total" : 824 }
{ "_id" : 6, "total" : 412 }
{ "_id" : 7, "total" : 213 }
{ "_id" : 8, "total" : 150 }
{ "_id" : 9, "total" : 86 }
{ "_id" : 10, "total" : 52 }
[...]
```

#### Interpreting the Results

freqs_of_matching_projs returns the count of how many match groups have a certain number of run results. This one gets a little more interesting. I’ve rearranged the output into a CSV for greater readability – see attached.
If we imagine a scenario where the data and matching process were perfect, every match group would have exactly 4 run results. Each of the 4 projects would link to the same person across whichever systems they were present in. If the person is only in one system, there’s no run results and no match group.



## exact_matches.py


#### Sample Output

```

```

#### Interpreting the Results




## project_review.py


#### Sample Output

```

```

#### Interpreting the Results





## matching_project_shapes.js 

2 options: https://gist.github.com/dehall/eba5b7ce4ca1f2c7c5708d0897efdb04


#### Sample Output

```
 
{ _id:
   { 'name-sex-dob-addr': 1,
     'name-sex-dob-parents': 1,
     'name-sex-dob-phone': 1,
     'name-sex-dob-zip': 1 },
  total: 1281 }
{ _id:
   { 'name-sex-dob-addr': 2,
     'name-sex-dob-parents': 1,
     'name-sex-dob-phone': 1,
     'name-sex-dob-zip': 1 },
  total: 52 }
{ _id:
   { 'name-sex-dob-addr': 1,
     'name-sex-dob-parents': 2,
     'name-sex-dob-phone': 1,
     'name-sex-dob-zip': 1 },
  total: 15 }
```


```
{ _id: ',addr,parents,phone,zip', count: 1281 }
{ _id: ',addr,addr,parents,phone,zip', count: 52 }
{ _id: ',addr,parents,parents,phone,zip', count: 15 }
{ _id: ',addr,parents,parents,phone,phone,zip', count: 14 }
{ _id: ',addr,addr,parents,parents,phone,phone,zip', count: 14 }
{ _id: ',addr,parents,phone,phone,zip', count: 10 }
```

#### Interpreting the Results




