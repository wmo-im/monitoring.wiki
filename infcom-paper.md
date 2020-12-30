# New WIS Monitoring
## Introduction
TT-Monitoring is tasked with developing new monitoring regulations and tools for the WIS2 / WIGOS -Era and to replace legacy GTS Monitoring. The GTS monitoring was developed to ensure the availability of data. However this has been largely unchanged for the time GTS existed. Even with the introduction of WIS, WIS monitoring largerly focused on the WIS services and the availability of GISCs and didn't revise the data availability.

Legacy GTS monitoring however is missing large parts of todays data exchange. It is restricted to bulletins on the GTS, it is restricted to RBSN stations. Statistics are difficult to generate for most of the NMCs. And so forth. 
Also there is currently no monitoring to keep track of the new major developments like evolution of WIS, WIGOS and Metadata. This is especially true for areas, where WIS moves away from active data push towards the use of Webservices or Cloud-Technologies.

TT-Monitoring seeks to review the different available monitoring tools like WISMON or the WDQMS, gather new requirements, complement the existing monitoring with new tools and can be seen as the evolution of the monitoring parallel to the evolution of WIS.

In this paper we sketch the new monitoring and the roadmap starting from the legacy monitoring, the current state of requirements, the implementation of a prototype and the future picture. Additionally we propose changes to the relevant manuals.
Further more INFCOM is asked to propose the roadmap and the changes to the manuals to EC for approval. 

We propose to extend the WDQMS (WIGOS Data Quality Monitoring System) and the WCD (WIS Common Dashboards) to fullfill the new requirements sketched out in this paper.

## Requirements for the new Monitoring
* New [requirements](requirements)

### Data availability
The legacy GTS monitoring is mainly focused on the data availability for specific WWW programmes. While the requirements of WWW programmes have increased we need to distinguish two different aspects. One is data availability - that is how many of the announced data is actually accessible on the network. This can be achieved by comparing the data large centers like GISCs receive compared to what is announced in OSCAR. In principle this is related to what the WDQMS already does for a subset of the available data (NWP view).

### Data receiption
The second aspect is the data receiption. This means, is it possible for a specific program to receive the data it needs. While data availability more or less is the "producers" view, data receiption is the view of the "consumer". In order to monitor this, it is important to select representative centers (regional distribution, size, responsibilities). Additionally, it is necessary, that these centers are reliable in the sense, that they can contribute to the monitoring with a sufficient availability for time series. In the following we call these centers sensor-centers.

### Metadata completeness
The usability of WIS is strongly dependent on the quality of metadata. Thus the future WIS monitoring needs to address these areas. Metadata completeness is a metric to distinguish visible and dark data on the network. Visible data is data, which can be found by users using the DAR mechanism in WIS, whereas dark data remains invisible to the broader community and is only available to specialist users if at all. This monitor thus needs to display the ratio of visible / all data with the aim to increase this value to 1.

In order to achieve this sensor centers need to report all data they receive which can then be cross-checked with the available metadata in the WIS catalogue.

### Metadata Quality / KPI
The quality of metadata is a meassurement for the usefullness of the metadata. Currently there is a lot of draft or auto-generated metadata on the WIS which only provides the basic information to users, often created from the legacy Volume C1. TT-Metadata developed Key Performance Indicators (KPI) which give a ratio for the quality of a given metadata with 0 being bad and 100 being perfect. 

The monitoring should display the amount of metadata with a given KPI with the aim to increase the KPI for all metadata. This can be achieved by checking all metadata on the catalogue against the KPI and displaying the percentage of metadata with KPI higher then XXXX percent.

### Monitor Metadata Version Updates
A different aspect of metadata monitoring is the introduction of new versions of the WMO Core Profile. Currently version 1.1, 1.2 and 1.3 are in use. The monitoring should be able to assess how new versions are introduced and follow-up on the progress. This is essential for the progress with WIS 2.0 as the new system will introduce service metadata and the possibility to announce topics for Pub/Sub.

### WIS2.0 Project Monitoring
Given the project timeline from TT-eWIS it is importand to monitor progress and project state along with possible escalation strategies in order to make sure the goals are reached on time.

### WIGOS
WIGOS station identifieres are transmitted already on the network. The monitor should also be able to accompany the transition from traditional station identifiers to WIGOS. 

## KPI
* Here be a description of the KPIs
* Here also be a note on how KPIs can be used when editing / adding / providing metadata

## Pilot
To implement all the different requirements pictured out in this document needs time and evolution. However it is important to discontinue the legacy GTS monitoring for the reasons described above. Thus, a first step will be the implementation of a monitoring pilot which can cover the most important functions of the legacy GTS monitor and which can later be extended as further requirements are implemented. As a starting point for this Pilot TT-Monitoring recommends the WDQMS, which has already proven valuable in discovering data gaps during the COVID-19 pandemic in WIS. Additionally the WDQMS already fullfills the monitoring requirements from the WMO Integrated Global Observing System which is strongly related to the monitoring of Data Availability and Data Receiption as described above.
### WDQMS
The WDQMS is described in  Attachment 2.4 of the Manual on the WMO Integrated Global Observing System (WMO No. 1160) (https://library.wmo.int/doc_num.php?explnum_id=10145) 
The current WDQMS system gets input from the assimilation of four different centers (ECMWF, NOAA, JMA and DWD namely). It displays the difference in the received data against the obersavtional schedule listed in OSCAR.
* Can someone please give more details on the current WDQMS

The WDQMS is able to produce different reports such as missing Synops and Upper-Air data during the COVID-19 pandemic which are used to address issues with NMCs. As a pilot for the replacement of the legacy monitoring the WDQMS needs to be extended. One addition is the processing of raw data (as opposed to the analysis data). That is, centers contributing to the WDQMS should transmit the data they receive in addition to the data they use in their NWP.
Another addition has to be an increase in contributing centers. As stated above it is important to involve different centers which are representative for a certain region. Currently, only large NMCs with good networking infrastructure on the MTN provide data to the WDQMS. In order to fullfill the requirements described in this paper, the WDQMS needs to be extended by the following as a first step
* Add raw data feeds in addtiion to the assimilated data
* Add more contributing centers to have a representative covering
* Issue reports for specific observations like
  * Antarctic Stations
  * Typhoon Warnings
  * IAEA Warnings
  * RBSN stations only

## Updates to the Documents
### Retire Manual on the GTS Attachment I-5
INFCOM is asked to propose to EC the retirement of Manual on the GTS (WMO-No. 386) Attachment I-5 and subsequently to stop the legacy GTS monitoring including SAM, IWM, SMM by dd.mm.20yy. Monitoring should be carried out as described in the following sections and be further evolved by follow-up on the requirements developed by TT-WISMON

### Replace in the Guide to the WMO Information System (WMO-Nr. 1061) (https://library.wmo.int/doc_num.php?explnum_id=10257) Part VIII with the following

8.1 Monitoring of WIS is intended to improve the exchange of information by WMO Programmes. This is divided in two parts:
* Ensure, that the services of the WIS centers are available and operate as expected (functional requirement)
* Ensure, that data for global exchange is accessible and usable for all WMO programmes as needed

The first requirement is fullfilled by the operation of two WIS Common Dashboards (WCD) which is constantly monitored by the GISC Watch Procedures. The second requirement is fullfilled by the operation of a WIS Monitoring Center and a WIGOS Data Quality Management System.

8.2 WIS Common Dashboard

8.3 GISC Watch Procedures
GISCs shall collaboratively deliver the “GISC Watch” operational monitoring of WIS  as described in the Annex to this paragraph in Appendix D.

8.4 WIS Monitoring Center
Compares the information available at WIS centres with the information that should be available according to the schedule of observations listed in OSCAR. 

8.5 Escalation strategies
WIS Ticket System

8.6 Information to support the network and quantitative monitoring of WIS shall be exchanged depending on the nature of the data. 
* For the WIS Common Dashboard information shall be exchanged using files in JSON format as specified at https://wis.wmo.int/WIS-Monitor-JSON. All GISCs shall provide the files.
* For the WIS Monitoring Centers information shall be exchanged in two formats
  * Unmodified in the format as it is received
  * HERE BE THE FORMAT OF ASSIMILATION DATA TRASMITTED TO WDQMS