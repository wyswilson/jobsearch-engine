# Job search engine: search quality in practice

A small job search engine with a simple PHP front end, built on Elasticsearch and MySQL, with a crawler and extractor written in Perl and Python. Its purpose is to show the role of tracking, measurement and evaluation in search quality.

The whole process is described in the article [Search quality in practice](https://wilsonwong.ai/writing/search-quality-in-practice) by Wilson Wong.

This is a demonstration, not production code. It was first written in 2016 and refreshed in 2020 for Elasticsearch 7.8.

## Installation

- ActivePerl (on Windows) or Perl, and Python
- PHP
- Elasticsearch
- MySQL

## Configuration and other instructions

- On Windows, unpack your Elasticsearch download and run the `.bat` file in the `bin` folder.
- Set the folder path, database connection details and Elasticsearch index path in `define.php`, `crawler/crawler.pl` and `crawler/extractor.py`.
- All the crawled job ads are in `crawler/rawcontent/`, for convenience.
- The SQL to create the `jobs` and `logs` tables in MySQL is in `jobsearch.sql`.
- The data extracted from the job ad HTML is also in `jobsearch.sql`. Committing data to git is not good practice, but it is there so readers can get up and running quickly and move on to the search quality aspects.
- The search metrics discussed in the article are in `searchmetrics.txt`.
- The main search page is `index.php`, which you can open once it is hosted on a web server such as Apache httpd.
- The files in the `crawler/` folder crawl job ads and extract structured text into MySQL.
