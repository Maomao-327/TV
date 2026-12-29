# My TVBox Source

This branch contains a personal TVBox configuration starter.

## Config URL

`https://raw.githubusercontent.com/Maomao-327/TV/my-tvbox-source/tvbox.json`

Paste that URL into the configuration/import URL field in a compatible TVBox client.

## Add your own sources

Edit `tvbox.json` and add only source APIs and live-stream URLs that you own or are authorized to use. Keep the JSON valid (double quotes, commas between items, no comments).

A typical site entry looks like:

```json
{
  "key": "my_site",
  "name": "My authorized source",
  "type": 1,
  "api": "https://example.com/api.php/provide/vod/",
  "searchable": 1,
  "quickSearch": 1,
  "filterable": 1
}
```

Replace the example URL with an API endpoint you control or have permission to use. The starter configuration intentionally contains no third-party streams or unverified source URLs.

## Update

Commit changes to the `my-tvbox-source` branch. The raw configuration URL stays the same.
