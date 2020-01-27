# What's new

Version 0.6.1 of this plugin will introduce an additional optional configuration parameter: **filter_tags**. 

This takes advantage of a recent change in Liveblog: Editors can tag their posts. We use this to make clear if a post has a national audience or is aimed at a regional readership. 

If the parameter is set, livebridge will forward only selected posts from a Liveblog source.

Please see the example configuration below for an example of how to set this up. 

There are no backward incompatible changes - if the setting is left out, everything is forwarded.

You can install the pre-release version of this update with pip:

```
pip install git+git://github.com/dpa-newslab/livebridge-liveblog@0.6.1-pre0#egg=livebridge-liveblog
```



```yaml

bridges:
-   active: true
    endpoint: https://?????.liveblog.pro/api/
    label: "Live News am Morgen - lsw"
    ed_note: "Only include posts with tags bdt and lsw"
    source_id: ?????????? 
    filter_tags: "lsw, bdt"
    type: liveblog
    targets:
    -   auth: admin
        event_id: '?????'
        type: scribble
-   active: true
    endpoint: https://?????.liveblog.pro/api/
    label: "Live News am Morgen - lby"
    source_id: ???????? 
    type: liveblog
    ed_note: "Only include posts with tags bdt and lsw"
    filter_tags: "lby, bdt"
    targets:
    -   auth: admin
        event_id: '???????'
        type: scribble
```