// create index

curl -XPUT https://search-meatnheat-4h2snfosrsqyslactur7whkfiy.eu-central-1.es.amazonaws.com/recipe?pretty=true -d '
{
    "settings" : {
        "index" : {
            "number_of_shards" : 1,
            "number_of_replicas" : 0
        }
    }
}
'




// create type

curl -XPUT https://search-meatnheat-4h2snfosrsqyslactur7whkfiy.eu-central-1.es.amazonaws.com/recipe/_mapping/profile?pretty=true -d '
{
    "profile" : {
        "properties" : {
            "title" : { "type" : "string", "store" : true }
        }
    }
}
'





// fill with data

curl -XPOST https://search-meatnheat-4h2snfosrsqyslactur7whkfiy.eu-central-1.es.amazonaws.com/recipe/profile/82cd7e5c-ac5d-11e7-abc4-cec278b6b50a -d '
{
    "title" : "Schinken Feige Baguette"
}
'

// search

curl -XGET https://search-meatnheat-4h2snfosrsqyslactur7whkfiy.eu-central-1.es.amazonaws.com/recipe/profile/_search?pretty=true -d '
{ 
    "query" : {
        "query_string" : {
            "query" : "Schinken"
        }
    }
}
'

