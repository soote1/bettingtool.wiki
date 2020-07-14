# Summary

The problem that we are trying to address with the following design is the data extraction process for the bettingtool system. The process consists of the following main tasks:

* Fetch the web pages having the data of interest from the online sports betting sites.
* Extract the data of interest from the web pages.
* Convert the data into a format which is compatible with the processor.
* Pass the data to the processor component.

The proposed solution is to build a configurable program that is able to extract the data of interest from several online sports betting sites in a concurrent way, keeping in mind important aspects like flexibility, scalability and resilency.

# Motivation

We decided to solve the problem using the previously mentioned strategy because we believe it will provide us with the following capabilities:

* Add/remove extraction logic for new online sports betting sites without affecting other components.
* Perform the extraction process efficiently.
* React to error scenarios caused by the online sports betting sites.
* Scale the extraction process horizontally so that we can reduce the wait time and support more online sports betting sites.

# Design

## General Idea:

We should have a set of workers for each online sports betting site. Each worker is going to have a single responsability and should be able to communicate with other workers using a messaging system (RabbitMQ). A single worker manager should be responsible for the workers' lifecycle.

In order to provide flexibility and scalability, the worker manager should depend on a configuration file which defines all the workers that should be started.

## Components:

![extractpr components](images/extractor-components.png)

### Worker Manager:

The Worker Manager is an object that handles the lifecycle of a set of workers. It depends on a configuration file to provide the following features:

* Create a set of objects recursively at runtime using reflection. These objects can represent a:
    * Worker.
    * Helper.
    * Dictionary.
* Create a list of processes and link them the corresponding worker object.
* Start a list of processes and run forever.
* Stop a list of processes when receiving a KeyboardInterrupt event.
* Terminate a list of processes after receiving a KeyboardInterrupt event.

### Workers:

| Worker        | Tasks         
| ------------- |-------------|
| Url Seeder    | <ul><li>Explore the online sports betting sites in order to find the urls for the available leagues.</li><li>For each league, find the urls for all available games. These urls should link to the bets page for the related game.</li><li>Store the games' urls in the redis server to reduce the calls to the online sports betting sites.</li><li>Send the oldest game url to the urls queue. Repeat the process every X seconds.</li></ul>|
| Url Consumer      | <ul><li>Listen for new urls on a specific queue.</li><li>Use a helper to get and extract the odds from the online sports betting sites.</li><li>Use a helper to send the odds to the processor</li></ul>|
| Cache Cleaner |<ul><li>Remove all the urls from the redis server to make the url seeder fetch new urls</li></ul>|

### Helpers:

| Helper | Tasks |
| -------| ------|
| Url Producer | <ul><li>Send an url to a specific queue so that it can be handled by a consumer.</li></ul> |
| Odds Fetcher | <ul><li>Perform a GET request on a given url to fetch the related web page.</li><li>Use an HTML parser to parse the received web page and extract the data of interest from the dom.</li><li>Convert the extracted data into a format that is compatible with the processor.</li></ul> |
| Odds Producer| <ul><li>Send the odds to a specific queue so that it can be handled by a consumer.</li></ul> |

## Configuration:

The extractor configuration is a json file that defines the set of workers that must be started by the worker manager. It has the following structure:

|Property|Description|
|--------|-----------|
|wait_time|A number representing the total seconds that the main process will sleep.|
|workers|A list of worker objects that will be managed by the worker manager.|

Each worker object has the following structure:

|Property|Description|
|--------|-----------|
|module|The module's namespace containing the worker class.|
|class|The class defining the worker behavior.|
|args|A list of objects that will be passed to the worker as arguments using dependency injection.|

The structure of the worker config is the structure for any object that should be created dynamically, so it can be used in the args property as nested args.

Example:

```json
{
    "wait_time":1,
    "workers":[
        {
            "module":"extractor.sample.caliente.workers",
            "class":"CalienteCacheCleaner",
            "args":[
                {
                    "wait_time":86400
                },    
                {
                    "module":"extractor.sample.common.cache",
                    "class":"CacheClient",
                    "args":[
                        {
                            "host":"localhost",
                            "port": 6379,
                            "db":0
                        }
                    ]
                }
            ]
        },
        {
            "module":"extractor.sample.caliente.workers",
            "class":"CalienteUrlConsumer",
            "args":[
                {
                    "host_name":"localhost",
                    "queue_name":"caliente_url_queue",
                    "durable":true,
                    "prefetch_count":1,
                    "wait_time":1,
                    "decode_format":"utf-8"
                },
                {
                    "module":"extractor.sample.caliente.workers",
                    "class":"CalienteFetcher",
                    "args":[
                        {
                            "parser":"lxml",
                            "correct_score_game_container_type":"table",
                            "correct_score_game_container_target":{"class":"correct-score"},
                            "odds_container_type":"button",
                            "odds_container_target":{"class":"price"},
                            "odd_label_target":"title",
                            "odd_price_us_container_type":"span",
                            "odd_price_us_target_class":{"class":"price us"},
                            "odd_price_frac_container_type":"span",
                            "odd_price_frac_target_class":{"class":"price frac"},
                            "odd_price_dec_container_type":"span",
                            "odd_price_dec_target_class":{"class":"price dec"},
                            "game_type":"correct_score"
                        },
                        {
                            "module":"extractor.sample.common.helpers",
                            "class":"RequestsHelper",
                            "config":null,
                            "args":[]
                        },
                        {
                            "module":"extractor.sample.common.helpers",
                            "class":"HtmlParserHelper",
                            "config":null,
                            "args":[]
                        }
                    ]
                },
                {
                    "module":"extractor.sample.caliente.workers",
                    "class":"CalienteOddsProducer",
                    "args":[
                        {
                            "host_name":"localhost",
                            "queue_name":"caliente_odds_queue",
                            "durable":true,
                            "delivery_mode":2,
                            "exchange":""
                        }
                    ]
                }
            ]
        },
        {
            "module":"extractor.sample.caliente.workers", 
            "class":"CalienteSeeder",
            "args":[
                {
                    "base_href": "https://sports.caliente.mx", 
                    "wait_time":1, 
                    "leagues_path":"/es_MX/Futbol",
                    "leagues_container_type":"div",
                    "leagues_container_target":{"class":"coupon-builder-for-sport"},
                    "league_url_type":"a",
                    "league_url_target":"href",
                    "games_container_type":"tr",
                    "games_container_target":{"class":"mkt_content"},
                    "odds_container_type":"a",
                    "odds_container_target":{"title":"Clic aquí para más apuestas"},
                    "odds_link_target":"href",
                    "html_parser":"lxml",
                    "target_leagues":["Premier-League"],
                    "url_delimiter":"/",
                    "target_games":[]
                },
                {
                    "module":"extractor.sample.caliente.cache",
                    "class":"CalienteSeederCache",
                    "args":[
                        {
                            "host":"localhost",
                            "port": 6379,
                            "db":0
                        }
                    ]
                },
                {
                    "module":"extractor.sample.caliente.workers",
                    "class":"CalienteUrlProducer",
                    "args":[
                        {
                            "host_name":"localhost",
                            "queue_name":"caliente_url_queue",
                            "durable":true,
                            "delivery_mode":2,
                            "exchange":""
                        }
                    ]
                },
                {
                    "module":"extractor.sample.common.helpers",
                    "class":"RequestsHelper",
                    "args":[]
                },
                {
                    "module":"extractor.sample.common.helpers",
                    "class":"HtmlParserHelper",
                    "args":[]
                }
            ]
        }
    ]
}
```

## Output:

The extractor output must have the following format in order to be compatible with the processor component:

| Property | Description |
| -------- | ----------- |
| game_id  | The url that was used to extract the odds. |
| game_type | The type of bet. |
| odds      | The corresponding odds for the related game in the related game type | 
| crawled_at | The time that represents the last attempt to crawl the data from the website. |

Example:

```json
{
    "game_id": "https://sports.caliente.mx/es_MX/e/9841864/West-Ham-United-vs-Watford", 
    "game_type": "correct_score", 
    "odds": [[" 1-0 ", "7/1", "8.00", "+700"], [" 0-0 ", "7/1", "8.00", "+700"], [" 0-1 ", "9/1", "10.00", "+900"], [" 2-0 ", "11/1", "12.00", "+1100"], [" 1-1 ", "19/4", "5.75", "+475"], [" 0-2 ", "16/1", "17.00", "+1600"], [" 2-1 ", "8/1", "9.00", "+800"], [" 2-2 ", "11/1", "12.00", "+1100"], [" 1-2 ", "10/1", "11.00", "+1000"], [" 3-0 ", "25/1", "26.00", "+2500"], [" 3-3 ", "50/1", "51.00", "+5000"], [" 0-3 ", "40/1", "41.00", "+4000"], [" 3-1 ", "16/1", "17.00", "+1600"], [" 1-3 ", "25/1", "26.00", "+2500"], [" 3-2 ", "28/1", "29.00", "+2800"], [" 2-3 ", "33/1", "34.00", "+3300"], [" 4-0 ", "60/1", "61.00", "+6000"], [" 0-4 ", "100/1", "101.00", "+10000"], [" 4-1 ", "45/1", "46.00", "+4500"], [" 1-4 ", "66/1", "67.00", "+6600"], [" 4-2 ", "60/1", "61.00", "+6000"], [" 2-4 ", "80/1", "81.00", "+8000"], [" 4-3 ", "125/1", "126.00", "+12500"], [" 3-4 ", "125/1", "126.00", "+12500"], [" 5-0 ", "100/1", "101.00", "+10000"], [" 5-1 ", "90/1", "91.00", "+9000"], [" 5-2 ", "125/1", "126.00", "+12500"]], 
    "crawled_at": "2020-07-13 22:37:11.078711"
}
```

## Risks:

The following risks should be handled by the implementation:

* The online sports betting sites can update the html templates (css classes, html tags) and the urls that we use to extract the data of interest.
* The online sports betting sites can rate limit our calls, causing communication problems with the server.
* Some online sports betting sites might not allow web crawling on several routes.

# Alternatives
Currently, we don't have any other alternatives, but we are open to receive them, so if you have something in mind that could improve the design, feel free to communicate it with the team.