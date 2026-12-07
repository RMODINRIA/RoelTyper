# RoelTyper

## Description

A single method type inferencer. Described in the Dynamic Language Symposium http://roelwuyts.be/publications/Pluq09b-RoelTyper.pdf

## Installation

To install RoelTyper on your Pharo image you can just execute the following script:

```Smalltalk
    Metacello new
    	githubUser: 'RMODINRIA' project: 'RoelTyper' commitish: 'v1.x.x' path: 'src';
    	baseline: 'RoelTyper';
    	load
```

To add RoelTyper to your baseline just add this:

```Smalltalk
    spec
    	baseline: 'RoelTyper'
    	with: [ spec repository: 'github://RMODINRIA/RoelTyper:v1.x.x/src' ]
```

Note that you can replace #v1.x.x by #master or by a tag such as #v1.0.0, #v1.0.x or #v1.x.x. The floating tags move to the latest release of their line, see [CONTRIBUTING.md](CONTRIBUTING.md#releases-and-semantic-versioning).

## Smalltalk versions compatibility

| Version     | Compatible Pharo versions |
|-------------|---------------------------|
| 1.x.x       | Pharo 7.0                 |
| master      | Pharo 6.1 - 13            |
