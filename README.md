# speechkit
A simple app to faciliate searching the UNGDC speech database.

Week 2 explorations of data showed that each country present for any given session gives exactly one speech that year,
and the speeches appear in inconveniently nested folders. All indexing info for each speech is present in the
filename of that speech within the nested folder.

Decided not to add a cleaner, since the text seems to have been thoroughly cleaned already.

To build with Docker:
docker build -t speechkit .

One-line tests:
docker run --rm -v "$PWD/data:/app/data" speechkit stats --by year --from 1990 --to 1994
docker run --rm -v "$PWD/data:/app/data" speechkit search "self-determination" --country ITA

Note that the db is imported from within local machine, as data ingest will run outside container in deployment.
