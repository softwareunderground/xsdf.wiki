_(this is a document I made a couple of years ago. It summarizes a lot of aspects that I think will become important when you want to make 'the true alternative'. A seismic data storage library that would be able to take the role that formats like PNG have nowadays. Open and used by everyone because use is easy, fast and free. I personally feel that the available solutions today - which have been there for some time already - did not succeed because they failed to handle all aspects that count)_


## General requirements
* [Project on github](ProjectLocation)
* [Everything available through git/svn on github](VersioningSystemAndAccessPoint)
* [Release under e.g. LGPL: anything goes as long as you do not hijack it](LicenseForm)
* [Will not use anything proprietary above OS level](StrategyTowardsUseOfProprietary)
* [Minimize dependencies](PolicyTowardsDependencies)
* [Internationalisation-prepared from day 1](InternationalizationStrategy)
* [Support SEG-Y Rev.1 in/out, Rev.0 in](SupportedSEGYPolicy)
* [The project focuses on storage and exchange of seismic data](ScopeOfDeliveredServices)

## General design
* [Core library covers minimal set](CoreLibraryDesign)
* [All I/O as adapters (enabling 'in-place' usage)](GeneralizedIOStrategy)
    - [Input-side adapters (like SEG-Y)](InputIOGeneralization)
    - [Output-side adapters (like SEG-Y Rev. 1)](OutputIOGeneralization)
* [Flat file hi performance implementation available](InternalPhysicalStorage)

## Release components
* [Cross-platform language delivers interfaces for different target languages](CrossPlatformAndLanguage)
    - libs/DLLs/jars etc. for different platforms
* [Tools (in-browser, loose) available on all target platforms](PlatformsForSupportTools)
* [Docs internationalized](DocSystemInternationalizationPolicy)
* [Target platforms: as many as possible](TargetPlatformsPolicy)
    - Starting with Windows/Linux/Mac
    - Android please
* [Versioning](ReleaseVersioningPolicy)
    - strong versioning
    - few releases
    - even fewer interface changes (once released)

## Data model
* [Handling of position identification](PositionIdentification)
* [Centralized semantic key repository](SemanticKeyRepository)
    - For headers at different levels
    - For semi-free format comments on different levels

## Programmer access
* [Quick access to header values on different levels](HeaderAccess)
* [Rich access possibilities to seismic data](SampleDataAccess)
    - Full random access
    - Virtual subsets
        + Random trace, slice
        + Ranged subsets (subcubes, line parts)
        + Polylines
* [Different ways to start writing](InitialWrite)
    - Start with one trace
    - Start with known parameters
* [In-place editing](InPlaceEditing)

## Data storage native format
* [Database-style modification](DataModificationPolicy)
    - support 'staged for commit'
    - write-locking mechanism when editing
* [Bricking supported](BrickingPolicy)
* [Compression if feasible](CompressionPolicy)
* [Full backward compatibility guaranteed](VersioningPolicy)

## Tools
* [GUI Tool to read (legacy) SEG-Y](SEGYImportTool)
    - Indicate keys (inl/crl, X/Y, tracenr/cdp/SP)
    - Add missing data
    - Make sure all harvested header data can be kept available
* Browser tools for view and edit
    - [Headers](BrowserToolHeaders)
    - [Sections (View only)](BrowserToolSections)
    - Specific data parts (Edit)
        * [Automated](AutomatedDataEditTools)
        * Manual
            + [Sample level 'spreadsheet'](SampleValueEditor)
            + [Interactive 'painting'](ManualPaintedEditing)