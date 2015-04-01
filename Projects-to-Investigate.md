### Xtreams

URL: http://www.squeaksource.com/Xtreams

#### Loading into Pharo 4.0
1. Load Xtreams-Support for XTPools
2. Define `ContextPart`
3. (ConfigurationOfXtreams project version: '1.3') load: 'Tests'

#### Questions
- How come some enumerating messages close the stream and others don't?
- `XTReadStream>>#detect:` references undeclared `NotFoundError`