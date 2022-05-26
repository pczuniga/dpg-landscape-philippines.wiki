## Health

### FASSSTER

The *Feasibility Analysis for Syndromic Surveillance using Spatio – Temporal Epidemiologic Modeler (FASSSTER)*  is a scenario based diseased modeling and surveillance tool developed by the Ateneo Center for Computing Competency and Research (ACCCRe) and funded by the Department of Science Technology. The FASSSTER system is the main operational disease surveillance system and modeling tool used by the National Government in decision making.  While initially developed for diseases like Dengue, the main use of FASSSTER right now is on COVID – 19 monitoring.

[[FASSSTER COVID-19](https://fassster.ehealth.ph/covid19/)](https://fassster.ehealth.ph/covid19/)

[[FASSSTER than COVID-19: The science used to forecast COVID-19 in PH](https://www.pchrd.dost.gov.ph/index.php/news/6532-fassster-than-covid-19-the-science-used-to-forecast-covid-19-in-ph)](https://www.pchrd.dost.gov.ph/index.php/news/6532-fassster-than-covid-19-the-science-used-to-forecast-covid-19-in-ph)

At the backend of FASSSTER is a data warehouse where various information systems submit data to be processed and visualized by FASSSTER.  In order to ensure the efficiency and accuracy of the data being submitted a HAPI FHIR server was set up at the backend of FASSSTER, and it is the HAPI FHIR server that receives the data from the various information systems and it is the one that translates the same date to a format that FASSSTER can process.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8fa9f943-116b-4685-a7d3-d48548d80530/Untitled.png)

*FASSSTER Dashboard*

HAPI FHIR is an open source implementation of the HL7 FHIR standard. It was developed by a community of developers with the goal of powering countries to attain interoperability world wide. HAPI FHIR is currently a nominated digital public good. 

[[HAPI FHIR - The Open Source FHIR API for Java](https://hapifhir.io/)](https://hapifhir.io/)

![Screen Shot 2022-01-19 at 11.51.56 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3b30a36e-379c-4bd8-90de-b768db95cefb/Screen_Shot_2022-01-19_at_11.51.56_PM.png)

*Use of HAPI FHIR worldwide*

<aside>
📌 Currently, FASSSTER is deployed nationally with various the National Government using the tool for COVID-19 decision making.  FASSSTER has been donated to the National Government and is currently housed in DOH

</aside>

### COVID KAYA

COVID Kaya was developed by the World Health Organization (WHO) to support the Philippine efforts against COVID-19. COVID  Kaya is a case management and a contact tracing application where COVID-19 cases are recorded. The system was designed to ensure that there will be a single repository of cases in the Philippines

[[COVIDKAYA](https://kaya.gocovid-19.org/covidkaya/#!/fragments/signin.html)](https://kaya.gocovid-19.org/covidkaya/#!/fragments/signin.html)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/cea61e53-5ad6-49e1-b3d2-3e76d2b1a2b0/Untitled.png)

[[COVID Kaya: A digital platform for COVID-19 information management in the Philippines](https://www.who.int/philippines/news/feature-stories/detail/covid-kaya-a-digital-platform-for-covid-19-information-management-in-the-philippines)](https://www.who.int/philippines/news/feature-stories/detail/covid-kaya-a-digital-platform-for-covid-19-information-management-in-the-philippines)

To quickly develop a system like COVID Kaya, the developers of the system used an existing digital public good, the [[DHIS2 system](https://dhis2.org/)](https://dhis2.org/). The DHIS2 system is the largest health information system in the world. It is being used by over 70 countries worldwide. The system can be used to store health data on different health related use cases. For COVID Kaya, DHIS2 was modified to include data on COVID - 19 contact tracing, testing and case management.

[[Home - DHIS2](https://dhis2.org/)](https://dhis2.org/)

<aside>
📌 COVID Kaya is currently deployed to various LGUs nationwide. All COVID-19 related data is stored in COVID Kaya. DOH owns and maintain the system

</aside>

### NCP DHIS2

The Nutrition Center of the Philippines is a not for profit organization in the Philippines to address malnutrition in the Philippines. One of their projects is to set up a DHIS2 instance that can be used by researcher, academicians and health facilities across the country.  The DHIS2 instance can be accessed here:

[[Nutrition Center of the Philippines DHIS 2 System](https://dhis2.ncp.org.ph/dhis-web-commons/security/login.action)](https://dhis2.ncp.org.ph/dhis-web-commons/security/login.action)

At the same time,  a version of DHIS 2 is available in NCP’s git page.

[[ec2dhis2docker/README.md at master · ncp-ph/ec2dhis2docker](https://github.com/ncp-ph/ec2dhis2docker/blob/master/README.md)](https://github.com/ncp-ph/ec2dhis2docker/blob/master/README.md)

<aside>
📌 The NCP DHIS2 instance is only a sandbox server for capacity building and is not deployed nationally.

</aside>

### WHO Polio  Data Collection ODK

The WHO together with UNICEF supports the Philippine efforts in collecting polio data in the country. This is used to produce regular situational reports. 

[https://www.who.int/docs/default-source/wpro---documents/countries/philippines/emergencies/polio/unicef-who-phl-sitrep-15-polio-outbreak-6feb2020.pdf?sfvrsn=43b22bb8_2](https://www.who.int/docs/default-source/wpro---documents/countries/philippines/emergencies/polio/unicef-who-phl-sitrep-15-polio-outbreak-6feb2020.pdf?sfvrsn=43b22bb8_2)

[https://philippines.ona.io/dashboard](https://philippines.ona.io/dashboard)

To support the submission of reports, an ODK (Open Data Kit) tool was developed. ODK is an open source data collection tool that can be used to collect data in low resource settings (i.e. only mobile phones can be used, low internet settings). The ODK allows data to be collected even in far flung areas of the country.

<aside>
📌 The tool is already complete and is being used for Polio data collection.

</aside>

### Wireless Access for Health

Wireless Access for Health (WAH) is a digital health solution deployed for local government units and small health facilities. It allows LGUs to monitor health data from facilities for more data centric planning on health related governance matters. WAH can be used for eClaims, and can be used to submit FHSIS.

[[Wireless Access for Health](https://wah.ph/#/auth)](https://wah.ph/#/auth)

WAH follows a digital-private partnership framework. WAH is supported and funded by organizations that believes in its mission to adress health inequities in the country. Through the WAH partnership, is a partnership that offers to transform local healthcare delivery. Through the WAH Partnership, local governments and health workers receive expertise and technology assistance on health governance, facility management, and PhilHealth financing. Working with LGUs and facilities, WAH changes the way health is done through tested change management processes accompanied by the deployment of the WAH Health Platform: An award-winning health management information system (HMIS) developed specifically for local governments and community health facilities.

WAH's Digital Health Platform is an award-winning open-source health management information system (HMIS) software developed specifically for local governments and community health facilities. It is validated by PhilHealth, endorsed by the Department of Health, and adheres to the Health and Primary Care Provider Network requirements of the Universal Health Care law.

<aside>
📌 The WAH Platform is privately owned and is already deployed in several locations nationwide.

</aside>

### CHITS OpenMRS

The Community Health Information Tracking System (CHITS) is a low-cost, open-source electronic medical record (EMR) system designed and developed for government health facilities. This system facilitates the responsiveness of public health decision-making and the improvement of effectiveness and efficiency of the delivery of healthcare services by local government units (LGUs).

The Community Health Information Tracking System (CHITS), as the first homegrown EMR system in the Philippines, employs an open-source, user-friendly, modular, and extensible system that enables automation of core processes in health centers and thereby contributes to the effective and efficient delivery of services. As a digital health application, CHITS helps health centers and rural health units (RHUs) in improving the delivery of health services by facilitating efficient data entry and storage through secure access of records by healthcare workers, expediting patient record retrieval, and minimizing waiting time of patients in clinics and RHUs. It helps health program managers and local chief executives with resource allocation strategies and organizational development by helping project patient load and understanding the usage of resources. Likewise, it provides a more efficient system for appointment and follow-up scheduling and, on a broader scale, a more responsive means of monitoring the health of the community through the data it accrues daily. Additionally, because CHITS facilitates timely entry of data at the local level, it has become easier for municipal and city health offices (M/CHOs) to generate the necessary health reports they will integrate into the Field Health Service Information System (FHSIS), the official reporting and recording system of the Department of Health (DOH) of the Philippines. The availability of updated, on-the-ground information from RHUs allows them to employ inter-health center integration within their jurisdiction in order to better track patients. This integration of community health data allows them to project logistical needs, which in turn enables them to efficiently and more effectively allocate supplies and human resources at the local level. Moreover, CHITS enhances their capability to regularly review the health of communities and detect possible outbreaks.

Nationally, CHITS is electronically connected to the Department of Health (DOH) and Philippine Health Insurance Corporation (PHIC) offices. This makes it easier for the DOH and related health institutions to receive and integrate reliable and up-to-date data from the local health facilities, which then helps improve the quality and timeliness of FHSIS reports and makes for better integration of data into various health programs. Through CHITS, the data from the communities is provided to DOH in a timely fashion and allows DOH to better monitor the implementation status of health programs and administrative performances of local offices. Aggregation of available health data according to required formats becomes uncomplicated. As for PHIC-related needs, CHITS was one of the earliest EMRs certified by PHIC and has been submitting claims to PHIC electronically as per directive since 2016.

<aside>
📌 The National Telehealth Center (UP Manila) owns and maintains the CHITS EMR. It is deployed nationally with LGUs supporting the funding for the EMR

</aside>

### PGH EMR OpenMRS

[https://sites.google.com/site/pghopenmrsmodules/](https://sites.google.com/site/pghopenmrsmodules/)

<aside>
📌 No update on the status

</aside>

### KIRA Chatbot

**GENERAL DESCRIPTION**

KIRA (Knowledge Informs Responsible Action / *Katuwang na Impormasyon para sa Responsableng Aksyon*) Kontra COVID is an automated chatbot launched by the Department of Health (DOH) to help disseminate critical information regarding COVID-19 to the public and facilitate self-checking for the disease via Facebook messenger, Viber, and the Kontra COVID PH webapp. TANOD COVID performs a similar function through SMS, providing even easier and wider accessibility for potential users.

**BACKGROUND AND PROBLEM**

When the COVID-19 pandemic hit the Philippines in the first quarter of 2020, the national government had to face a healthcare crisis that was made worse by misinformation and confusion regarding the quarantine protocols being implemented, the options available to citizens for testing and treatment, and even the disease itself—particularly its symptoms and risk factors.

**SOLUTION AND IMPACT**

After extensive consultations and development, the DOH, through its Health Promotion Bureau and Knowledge Management and Information Technology Service, KIRA KontraCOVID on 30 April 2020. KIRA is an automated chatbot that allows citizens to access important information on COVID-19 via an interactive interface that emphasizes user-friendliness and understandability.

Screenshot of KIRA on different platforms (website, Viber, Messenger) (

*Source: Department of Health*

)

[https://lh6.googleusercontent.com/7huGWp1i-XBBeD5wtUvJqY_-HJT0-Z1i5i6oaHZq7cqEF_bXCVpX80FUhx9PHIIRATXaXGUdtKFum-z6GSxDlEQJMdl7T_hjEr6KwSb-wzxOqOskbXDoRaqR8MtArVvs8PWCiig](https://lh6.googleusercontent.com/7huGWp1i-XBBeD5wtUvJqY_-HJT0-Z1i5i6oaHZq7cqEF_bXCVpX80FUhx9PHIIRATXaXGUdtKFum-z6GSxDlEQJMdl7T_hjEr6KwSb-wzxOqOskbXDoRaqR8MtArVvs8PWCiig)

[https://lh3.googleusercontent.com/WZm8-kK6tDzJV4m4TuK3nz-GX-A1GSYsPgEPCND5gsy3QEj_SL27lcg1poh_qMs9HVnBlL7LadR3UhH3r9FyUh5qR9mYKU4loFMYXkRDMH7Pc4NyXPFVNd3v6hos9vQwm9_5rUw](https://lh3.googleusercontent.com/WZm8-kK6tDzJV4m4TuK3nz-GX-A1GSYsPgEPCND5gsy3QEj_SL27lcg1poh_qMs9HVnBlL7LadR3UhH3r9FyUh5qR9mYKU4loFMYXkRDMH7Pc4NyXPFVNd3v6hos9vQwm9_5rUw)

[https://lh4.googleusercontent.com/IvbBokVcmdySBHuzaVcJUhkj4CXAFKLRI9MIKu_4vYM1HBfJPEDhELWdJNuWN8HD2yL1x8LxPH3PbhIQUErya70d09iUEWfmJjZtKJ5dGMX4LsMWLWW7A7MW3QYeFzalLvTHRXg](https://lh4.googleusercontent.com/IvbBokVcmdySBHuzaVcJUhkj4CXAFKLRI9MIKu_4vYM1HBfJPEDhELWdJNuWN8HD2yL1x8LxPH3PbhIQUErya70d09iUEWfmJjZtKJ5dGMX4LsMWLWW7A7MW3QYeFzalLvTHRXg)

Apart from simple information dissemination, KIRA also provides a digital triage function where citizens can report their symptoms and receive advice on what actions need to be taken next. KIRA is able to process this information by asking self-assessment questions that would identify one’s health condition, mild or severe symptoms, date of onset of symptoms, existing vulnerabilities, and level of exposure to COVID. This then allows the program to categorize and tag users as either low risk, a probable case, a suspected mild case, or a suspected moderate to severe case. This assessment, however, is not designed or intended to take the place of a medical consultation or an actual COVID test.

[https://lh3.googleusercontent.com/_oZy-v3jEwlMQfX8e6hFHEfNFe2gKboXDZge-5egdbMRMZD9kCjyr_PFx9Q90wxu51rARd--Em-9osrAB5vQUb4nZ_qqXihnz1pVzYNp3swDtJppBit2IR9US-pVF0W8wFhNAFM](https://lh3.googleusercontent.com/_oZy-v3jEwlMQfX8e6hFHEfNFe2gKboXDZge-5egdbMRMZD9kCjyr_PFx9Q90wxu51rARd--Em-9osrAB5vQUb4nZ_qqXihnz1pVzYNp3swDtJppBit2IR9US-pVF0W8wFhNAFM)

Screenshot of KIRA Triage Results (*Source: Department of Health*)

<aside>
📌 The KIRA system is deployed nationally. The system is already deployed at DOH.

</aside>

### OpenIMIS

**Advancing the 2030 Agenda through openIMIS**

The openIMIS initiative works to include excluded populations into social (health) protection schemes by improving the schemes’ data and information management capacities through openIMIS. openIMIS is the first open-source software for the linking of the beneficiary, provider and payer data.

It benefits the management of the social health protection system by optimizing process flows, promoting transparency, enhancing financial management, and providing a means for beneficiary identification and tracking.

**openIMIS Community of Practice in Asia**

As part of this initiative, AeHIN is leading the formation of an openIMIS Community of Practice (CoP) in Asia. This community engages with ministries, health education institutions, medical student associations, interoperability labs, and related groups to explore possible use cases for openIMIS implementation in Asia, particularly in the academic setting. To support the application of ICT solutions for social health protection, the openIMIS CoP in Asia works on contextualizing capacity-building strategies and supplementary knowledge materials with the specific needs of countries.

These insights are also expected to refine knowledge products on ICT solutions for social (health) protection at the global level.

<aside>
📌 The OpenIMIS instance in the Philippines is deployed for sandbox testing and capacity development only

</aside>

### eHatid LHIE

The City Government of Cagayan de Oro pushes forward with its response to the government’s call for Universal Health Care with its Smarter and Integrated Local Health Information System for Cagayan de Oro City (SmILHIS CDOC) Project. The SmILHIS CDOC Project will integrate the eHATID LGU (eHealth TABLET for Informed Decision-Making of Local Government Units) application, which will aid CDOC’s City-Wide Health System in gathering and storing data from patients and generating reports for the Department of Health (DOH) and the Philippine Health Insurance (PhilHealth).

**eHATID LGU**

The eHATID LGU technology, developed by the Ateneo de Manila University’s Institute of Philippine Culture (AdMU IPC) and supported by the Department of Science and Technology – Philippine Council for Health Research and Development (DOST-PCHRD), is an electronic medical record (EMR) system that can be accessed offline by LGUs, regional health units (RHUs), and other government entities who have signed up for the service. Since its inception in 2012, the application aims to improve patient data management, doing away with the clutter and redundancies of paper-based records systems and allowing RHUs to input their data electronically even without the internet. The EMR system also provides RHUs and LGUs with health data analytics and a mayor-doctor communication system that may assist local governments and their healthcare institutions in making informed decisions before implementing health programs.

Other than the Philippine Council for Health Research and Development, the eHATID LGU technology taps other DOST agencies like the Advanced Science and Technology Institute (ASTI)’s cloud and research service, COARE (Computing and Archiving Research Environment), for its database and the Technology Adoption and Promotion Institute (TAPI) for the EMR system’s distribution to LGUs through its Technology Innovation for Commercialization (TECHNiCOM) Program.

<aside>
📌 The eHatid LHIE is deployed in several LGUs nationally. A community of practice is being formed to support further development.

</aside>

## Nutrition

### Prism Collect

PRISM Collect is a customized Open Data Kit Collect (ODK) Collect app that is use for Philippine Rice Information System (PRISM) Project of Department of Agriculture (DA) for field data collection. It replaces the paper based data collection with electronic form installed on an android phones capable of geolocation. PRISM collect is designed to collect data nationwide, gathering field data condition, farmers interview, GPS and images in the field.PRISM Collect is designed to send collected data through internet/network using cellular network or WiFi during the data collection. It can also collect data offline and sends the collected data when back online or copy the instances from the device and upload it to the server.

[https://prism.philrice.gov.ph/](https://prism.philrice.gov.ph/)

<aside>
📌 No update on the status

</aside>

### IRRI Data Collection Commcare

**Background**

Paper-based questionnaires have been a standard data collection tool for many researchers and development practitioners. Among the mobile data collection platforms available, CommCare provides functionality for data collection, analysis and sharing. Designed by Dimagi, Inc., CommCare was identified by the Australian Centre for International Agricultural Research (ACIAR) as a useful, effective tool to facilitate Monitoring and Evaluation (M&E).

CommCare is an app-based data collection tool that is currently used by the Closing Rice Yield Gaps in Asia (CORIGAP) project to gather agronomic and socioeconomic-related data.

**Challenge**

Researchers from a variety of disciplines traditionally use paper-and-pencil interviewing tools to gather data from their respective fields. However, human error can jeopardize the integrity of these data during manual collection, collation and analysis.

Using real-time data collection tools such a CommCare can help facilitate thistype of evidence-based decision making for impact at scale.

**How does it work?**

CommCare is an app-based data collection tool that is currently used by CORIGAP to gather agronomic- and socio-economic-related data. It has two main components:

*CommCare HQ* is the application-building environment that offers an array of features for data point validation; calculate and display configurations for easier interviewing; and is operated through a cloud-based server with unlimited data storage. CommCare HQ receives data submitted by mobile workers and allows management of access to data and mobile workers.

*CommCare Mobile* is a free Android-supported application for mobile workers who personally visit community/survey locations to gather data from the target respondents. It has integrated audio visual multimedia, enables the use of multiple languages, and allows for off-line data collection. In addition, data transmission is enabled once internet connectivity is available.

<aside>
📌 The CommCare system is used by IRRI for data collection.

</aside>