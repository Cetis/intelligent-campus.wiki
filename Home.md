# Jisc Intelligent Campus: Investigation of data and information requirements

This wiki describes the work that Cetis is carrying out to support [Jisc's Intelligent Campus R&D project](https://www.jisc.ac.uk/rd/projects/intelligent-campus), researching the use of data to inform future campus developments.

Our investigations are based on a range of [intelligent campus use cases](https://intelligentcampus.jiscinvolve.org/wp/use-cases/) developed by Jisc. An important context of the project is that requirements are based on Jisc's successful [Learning Analytics Service](https://www.jisc.ac.uk/learning-analytics), including its exising repository of student data, the [Learning Data Hub](https://docs.analytics.alpha.jisc.ac.uk/docs/learning-data-hub/Home).

The main output of our work is an [intelligent campus data specification](https://github.com/Cetis/intelligent-campus), which forms the main Github repository. Implementers and technical staff may wish to delve into the technical details, and we would welcome contributions to the [Github repository](https://github.com/Cetis/intelligent-campus). You can raise issues on the [Github issue tracker](https://github.com/Cetis/intelligent-campus/issues). 

# Wiki Contents
The wiki contains:

- [Information model diagram](https://github.com/Cetis/intelligent-campus/wiki/Information-Model)
- [Evaluation of the Jisc use cases](https://github.com/Cetis/intelligent-campus/wiki/Use-Cases:-Evaluation)
- [Detailed narrative examples of use cases, showing relationship to the Information Model](https://github.com/Cetis/intelligent-campus/wiki/Use-Cases:-detailed-narrative-examples)
- [Existing algorithms used to process relevant data](https://github.com/Cetis/intelligent-campus/wiki/Algorithms-Catalogue)
- [External data standards and data sources used](https://github.com/Cetis/intelligent-campus/wiki/Data-Standards-and-Data-Sources)
- [Catalogue of the types of measures or feedback used to quantify or describe situations relevant to intelligent campus data](https://github.com/Cetis/intelligent-campus/wiki/Measures-Catalogue)
- [Capability model allowing a quick assessment of the maturity of a provider's campus location data](https://github.com/Cetis/intelligent-campus/wiki/Campus-location-data-capability)

# Outline of work

The starting point for our work was Jisc's list of use cases, supplemented by interviews with interested staff in universities and at vendors of HE systems software. We examined each use case in order to gain a deeper understanding of ‘the intelligent campus’ concept and to identify and list data requirements. We developed a process to analyse the use cases formally. This involved creating for each use case a description of its core functionality, brief descriptions of examples from the use case, and specific measures suggested or used in the examples. This analysis is available in the [Evaluation of the Jisc use cases](https://github.com/Cetis/intelligent-campus/wiki/Use-Cases:-Evaluation) section of the wiki.

To help to structure and understand the data and information requirements derived from the use cases, we developed an information model with a [diagram](https://github.com/Cetis/intelligent-campus/wiki/Information-Model) to support it. This model linked elements in the vendor landscape (services and products) with Jisc analytics products built on the Learning Analytics infrastructure, with use cases and case studies, and with the technical specification products, including Methods, Measures and their Context.

Elements of the data requirements information include a comprehensive List of Measures encountered in the examination of use cases, which we brought together in a [Measures Catalogue](https://github.com/Cetis/intelligent-campus/wiki/Measures-Catalogue). These range from ‘Unstructured Feedback’ to ‘Environment Monitoring’ to ‘Location’ to ‘Energy Use’. In accord with our information model, we analysed each measure for the methods used to obtain the data, the contexts in which measurement was carried out, the basis of any algorithms used, privacy implications and sources. This information provides the list of data requirements. During this work, we referred to a variety of existing data standards and data sources listed [here](https://github.com/Cetis/intelligent-campus/wiki/Data-Standards-and-Data-Sources).

We then prioritised these requirements, in order to focus on those that were most advanced in activity within the HE sector, evidenced by our interviews with staff, supplemented by our own and Jisc’s knowledge, and likely to be the most immediately tractable in terms of data acquisition. Looking at practical data collection issues at the start helped us to keep our feet on the ground in respect of implementation issues. The areas we agreed to focus on were environmental sensing and wayfinding, typified by the following use cases (links are to our evaluations, which also contain a link to the use cases): [Building analytics](https://github.com/Cetis/intelligent-campus/wiki/Use-Cases:-Evaluation#building_analytics), [Intelligent spaces for learning](https://github.com/Cetis/intelligent-campus/wiki/Use-Cases:-Evaluation#intelligent_spaces_for_learning), [Finding your way](https://github.com/Cetis/intelligent-campus/wiki/Use-Cases:-Evaluation#finding_your_way) and [I think I know the way](https://github.com/Cetis/intelligent-campus/wiki/Use-Cases:-Evaluation#I_think_I_know_the_way).

We are mapping the data requirements to existing data in the Learning Data Hub to enable links between the two types of data.

# The Cetis team

- Alan Paull (alan@cetis.org.uk)
- David Sherlock (david@cetis.org.uk)
- Li Yuan (li@cetis.org.uk)
- Scott Wilson (scott@cetis.org.uk)