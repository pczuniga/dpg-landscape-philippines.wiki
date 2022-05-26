# Introduction

The term **Digital Public Goods (DPG)** is not yet a widely used term in the Philippines. As can be seen in the DPGA registry, only one Philippine made technology has been recognized at the registry.  For this starter toolkit,  we will be widely using the term Open Source Technology (OST) and will discuss later how OSTs can be transformed to become DPGs. The Philippines has been using DPGs and OSTs since the 1990s, however there are still gaps and challenges in the full adoption of these technologies. We will present in this work actionable recommendations on how an OST can be developed into DPGs and how these technologies can be deployed and scaled up nationally.

## Philippine use of Open Source Technologies

The Philippines has been exposed to Open Source Technologies (OST) since the early 1990s with the academe and government leading the way in the adoption of OST. The University of the Philippines became one of the first universities in the Philippines to adopt Linux based operating systems as one of the main operating systems used in their computer laboratories.  The University has also partnered with Open Source providers to provide trainings and capacity building with their faculty members.

The Advanced Science and Technology Institute (ASTI) under the Department of Science and Technology (DOST) on the other hand, is the lead agency when it comes to government use, adoption and innovation of open source software. ASTI lead in the development of the Bayanihan Operating System which was a Filipino made operating system based from Linux. Another hub when it comes to the use of OSTs is the UP Manila National Telehealth Center (NTHC). The NTHC developed and deployed the first Electronic Medical Record system in the Philippines (CHITS) which is based on the Open Medical Record System (OpenMRS). 

During the COVID-19 Pandemic, the Philippine Government, though various initiatives utilized OSTs. The FASSSTER data dashboard used the HAPI FHIR Server as its data warehouse. The HAPI FHIR server is an open source FHIR server that can be used for interoperability and data warehousing. The COVID Kaya which is the main COVID-19 information system was developed using DHIS2. 

Currently, the Philippine Government is using the Modular Open Source Identity Platform (MOSIP) as the main platform for the Philippine National Identification System (PhilSYS). MOSIP is an open source foundational identification system. 

## Relevant Policies and Guidelines

While the Philippine government is one of the early adopters of OSTs. There are limited government policies indicating the use of OSTs nationally. Early on, there is a government policy (cite) that provides preferential treatment to use of OSTs in government offices, however, this has not been pursued as there were challenges in the adoption of OSTs in government projects and offices ([https://pczuniga.notion.site/Challenges-84cf6d0733df4af6b3ffdcaa06917096](https://www.notion.so/Challenges-84cf6d0733df4af6b3ffdcaa06917096))

Despite these, several efforts have been done and implemented to mainstream the use of OSTs nationally, particularly in government use.

### FOSS Bill

In 2007, Representative Teodoro Casino filed HB 5769 (An Act Promoting the Development and Use of Free/Open Source Software (FOSS) in the Philippines, and thereby amending RA 3019 or the Intellectual Property Act).  The main features of the act are:

- Promote preferential use of FOSS in ICT
- Adopt mechanisms so that government can purchase FOSS without compromising security, stability and robustness
- Develop Filipino professionals and scientists in the field of information technology and ICT by promoting FOSS.

The said bill, mandates government to consider FOSS in government procurements and avoid vendor lock-in and dependence. In terms of licensing, the FOSS bill requires that all derivatives, modifications and customization done by government shall remain with government, provided that these modifications are not to be used for *commercial services.*

The bill also requires that RA 8293 (Intellectual Property Code of the Philippines) be amended to include the following item:

> ANY STANDARD, PROTOCOL, SPECIFICATION, AND COMPUTER
PROGRAM/SOFTWARE, WHICH IS GENERALLY KNOWN AS FREE/OPEN
SOURCE SOFTWARE OR FORM PART OF EXISTING OPEN STANDARDS, OR
ANY OF THEIR DERIVATIVES.
> 

in the list of items that are non-patentable as listed in Section 22 of the said code

[](https://www.ombudsman.gov.ph/UNDP4/wp-content/uploads/2013/01/FOSS-Bill-Final-Draft.pdf)

[[INTELLECTUAL PROPERTY CODE OF THE PHILIPPINES - AN OVERVIEW](https://www.chanrobles.com/legal7code.htm#.Yl933pNBw6A)](https://www.chanrobles.com/legal7code.htm#.Yl933pNBw6A)

[](https://dict.gov.ph/ictstatistics/wp-content/uploads/resources/NICTEF.pdf)

[](https://dict.gov.ph/ictstatistics/wp-content/uploads/2020/03/EGMP-2022.pdf)

### e-Government Masterplan and National ICT Ecosystem Framework

The e-Government Masterplan of 2022 (eGMP2022) was developed to present a medium term plan for the adoption of ICT systems in government systems. At the same time, the National ICT Ecosystem Framework (NICTEF) provides a landscape analysis on the current ICT innovations that can be utilized nationally.

The eGMP2022 emphasizes the importance of using open technologies with focus on open governance frameworks. Open Governance frameworks includes the use of Open Data, Open APIs and Open Standards. The focus of eGMP 2022 is on interoperability and transparency of government systems.

![image](https://user-images.githubusercontent.com/6096067/170502314-97ea6031-1417-477c-848f-a296c9cf9dba.png)


The NICTEF supports the plans mentioned in the eGMP2022 by presenting a landscape of technologies that can be used for innovative solutions. Part of the technologies presented in the landscape analysis include: Big Data, Artificial Intelligence, Cloud Computing, Digital Health etc... One common theme among these technologies is the need for robust open data platforms that will enable the sharing of data among the different stakeholders. 

While both eGMP2022 and NICTEF didn’t mention the importance of OSTs, these policy papers highlighted the importance of data sharing, interoperability and integration of information systems.  It is imperative that vendor lock in is prevented to ensure that systems can share data with one another. It is important that while the policies are neutral on the type of solutions, agencies would still be able to procure open source solutions. 

**Case Study DSWD Model**

Individually, Agencies developed their own efforts in using FOSS. One of these agency is DSWD. In 2006, DSWD released MC 18.  In this MC, DSWD mandated the use of FOSS in agency procurements and in all software systems used by the agency. The following are the key points of the MC:

- System Audit : The MC requires the DSWD MISS to conduct an audit of the software and hardware that are being used by the employees
- Capacity Building: Develop a capacity building program for employees so that they can be adept in using OSTs
- Migration: All unlicensed software will be removed, and either replace the software with a software with license or an open source software.
- New Purchases: For new purchases, hardware should contain no licensed software, and open source software will be installed instead
- In case new systems will be developed, the development should use open source tools.

[https://www.dswd.gov.ph/issuances/MCs/MC_2005-001.pdf](https://www.dswd.gov.ph/issuances/MCs/MC_2005-001.pdf)

# Recommendations

## Community Building and Capacity Development

One of the challenges in deploying open source technologies in the Philippines is the lack of targetted communities of practice for open source technologies. A community of practice is a group of users that share experiences in working with an OST. Usually, communities would have

1) Technical forums where details and issues on a particular OST can be discussed. This is also an area where the software development roadmap for the OST can be presented.  OST developers should be part of the forum to ensure that the requests, bugs discussed in the forum.

2) There should be regular meet ups and conference where hackathons are done so that new modules can be designed and developed. 

3) A governance mechanism can also be implemented to ensure that the community is organized properly, and knowledge sharing can be done in a more regular basis. 

[[Open Source groups in Philippines](https://www.meetup.com/topics/opensource/ph/)](https://www.meetup.com/topics/opensource/ph/)

[[Our Initiatives - Devcon PH](https://devcon.ph/our-initiatives/)](https://devcon.ph/our-initiatives/)

**Capacity Building for DPGs**

One important area in implementing DPGs locally is the development of awareness among technology students regarding the importance of DPGs. To support such an effort, the University of the Philippines together with MOSIP offered a course on Digital Public Goods with focus on Digital Identify. The course was offered to university technology students to make them aware of the importance of DPGs and for them to see the evolution of DPGs from being university based projects to actual solutions that are being used globally. The [[syllabus for the course can be seen here:](https://www.notion.so/https-pczuniga-notion-site-Digital-Transformation-Essentials-Trusted-Digital-Identity-c114fc485115-7a8e0f3372d54909a7222ec7bc5b6021)](https://www.notion.so/https-pczuniga-notion-site-Digital-Transformation-Essentials-Trusted-Digital-Identity-c114fc485115-7a8e0f3372d54909a7222ec7bc5b6021) 

[[UP DCS partners with MOSIP, offers course on Trusted Digital Identity](https://dcs.upd.edu.ph/news/dcs-partners-mosip-offers-course-trusted-digital-identity/)](https://dcs.upd.edu.ph/news/dcs-partners-mosip-offers-course-trusted-digital-identity/)

## Terms of Reference

The terms of reference (TOR) for a public procurement describes the specifications for a proposed item that will be procured by Government. A TOR will serve as basis for the different components that will be included in a procurement package. A TOR can be crafted so that it can be technology neutral and to avoid vendor lock in. For ICT related procurements, we reviewed some sample TORs released by government agencies and looked at how open source technologies/licenses are considered in these TORs. 

[](https://www.dbm.gov.ph/wp-content/uploads/Bids/RFE/RFE2015/REI_Software.pdf)

[](https://bfp.gov.ph/wp-content/uploads/2021/05/ICT-Software-2021-7.pdf)

[](https://zrc.pshs.edu.ph/wp-content/uploads/2021/10/PUBLIC-BIDDING-DOCUMENT-ICT-SOFTWARE-REBID.pdf)

**Hardware Procurement**

For hardware procurement, it is important that the hardware to be procured would be technology neutral and would allow any technology to be installed in the hardware. It is not advised that specific technologies are specified in hardware procurements, unless there are no other options. 

![image](https://user-images.githubusercontent.com/6096067/170502433-b63b0670-af2e-41c7-aa57-8ece9727ece4.png)


Sample Hardware TOR with specified technologies

In the above sample, it can be seen that the proponent of the TOR prefers having proprietary license as part of the hardware procurement. 

It is also important that if proprietary licenses will be procured, it is clearly specified in the TOR that these licenses will be included in the package and that the terms of the license is clear.

![image](https://user-images.githubusercontent.com/6096067/170502506-5d64d5b0-9d6e-4a4e-b3b0-847fdd37635e.png)

Sample License/Subscription Provision

**Software Development Procurement**

Aside from hardware procurements, government are also procuring software (either developed software or customized off the shelf software (COTS)). If software is developed from scratch, then it is important that the TOR includes provision on:

- Capacity development to ensure that that the procuring entity’s IT team will be able to sustain the system.
- Use of open source technologies within the developed software so that the procuring entity’s IT team will be able to modify the system without proprietary licenses.
- The software should use Open APIs and Open Standards to ensure that it can integrate with other information systems.

In case of using COTS, the provisions on software licenses should be clear as proprietary COTS would have limited licensing flexibility as compared to Open Source COTS

![image](https://user-images.githubusercontent.com/6096067/170502548-3d16b05f-19a4-4708-b345-328671ca9f8a.png)

For software development TORs it is also that maintenance and warranty is clear especially if the procured system is a COTS.

**Case Study: PSA Philsys Systems Integrator** 

The national ID system (Philsys) is based on the Digital Public Good - [[MOSIP](https://mosip.io/)](https://mosip.io/) . As such the TOR for the Systems Integrator is designed to work with Open Source solutions. The Systems Integrator is the vendor responsible for configuring the MOSIP technology to ensure that it will work within the Philippine context. The key highlights of the TOR (relevant to OSTs) are as follows:

- The whole technology stack for Philsys should interoperable, fully owned by Government and should follow **technology neutrality.**  By being technology neutral, Philsys becomes *exchangeable* and *upgradeable*
    
   ![image](https://user-images.githubusercontent.com/6096067/170502650-227f7163-e8b5-4d40-9a2a-16b63206f89e.png)
    
    Technology Neutrality Provision (Philsys TOR)
    
- The Philsys will adopt *open standards and open source software to* ensure reduced risks of technology and vendor lock-in or dependency.
    
  ![image](https://user-images.githubusercontent.com/6096067/170502686-5afee9e0-393f-4f87-976e-c950e1bce26c.png)
    
    Open source provision (Philsys TOR)
    
- Hardware procurement (biometric devices, computer) should be based on *open technologies* and standards.
- Provision that OSTs be used in each of the components of the Philsys implementation.
- Adoption of Service-oriented architecture to ensure that each component of the Philsys can be modular and easily replaceable.  This enable decoupling among the various tools and technologies used in Philsys. The Philsys should also be interoperable with other Government information systems.
    
   ![image](https://user-images.githubusercontent.com/6096067/170502752-4e260af0-232e-457b-b413-6c30155b1ac7.png)
    
    Integration and Conformance to Global Standards (Philsys TOR)
    
- The Philsys should supoort open and global standards.
- The operating system used for the computers should be able to support Windows and Linux platforms.

![Conformance to Global Standards (Philsys TOR)](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6574c217-546b-4bd2-bbe0-855958249aff/Screen_Shot_2022-05-02_at_12.53.58_AM.png)

Conformance to Global Standards (Philsys TOR)

The Philsys SI TOR is a good example of how TORs can be written to have preference on digital public goods / OSTs. It was designed so that OSTs can be used at the various components of Philsys. By designing the TORs as such, it ensures that the technology becomes:

- Sustainable : the IT teams of the procuring entity will be able to support the system
- Scalable: The technology can be deployed on a larger scale
- Flexible: The technology can be adopted even with changing components.

## Business / Sustainability Models

One of the gaps we have seen in open source solutions is the sustainability and business model for these solutions. While development for OSTs can be sourced through start up fundings or research fundings, sustaining these fundings or making open source solutions profitable has been a challenge for the developers. 

The government, either via DICT, DTI or DOST has been providing funding either to start ups or to researchers to develop their own open source solutions. Examples of these are the following

[[DICT to help startups get access to gov't funding](https://dict.gov.ph/dict-to-help-startups-get-access-to-govt-funding/)](https://dict.gov.ph/dict-to-help-startups-get-access-to-govt-funding/)

[[Call for Proposals](https://www.pchrd.dost.gov.ph/downloads/call-for-proposals/)](https://www.pchrd.dost.gov.ph/downloads/call-for-proposals/)

However, after the initial funding, the challenge is how the solutions can be sustained or monetized. One limitation to open source technologies is that the actual system cannot be sold in a proprietary manner and remain open source. While this is an inherent limitation, there are models in which developers of open source technologies can still sustain the product and develop a business model around it. The DOST via TAPI has supported the commercialization of technologies developed via DOST funding .

**Make the source code public.** By sharing the source code publicly, it allows other developers to work on the product and continuously expand it and sustain it. DPGs like MOSIP or OpenMRS are available. Because the source code are available in github, modules (in case of OpenMRS) are independently being developed and hence making the technology more localized and adopted to local needs.

**Funding Applications.** For many technologies developed as an OST, applying for funding has been one of the most sustainable model. While local funding is limited to government initiated programs, there are international programs like the Digital Square Funding rounds that support the enhancement of Digital Public Goods in health in a longer period. Fundings like these are offered to support the enhancement of existing open source technologies. 

[[Digital Square Launches New Funding Opportunities - Digital Square](https://digitalsquare.org/blog/2021/11/3/digital-square-launches-new-funding-opportunities)](https://digitalsquare.org/blog/2021/11/3/digital-square-launches-new-funding-opportunities)

 **Service Provider Model.** Another possible business model for open source technologies is the service provider model. This is usually offered by technology innovators that have developed a technology and would make the technology open source. At the same time, given that they have the skills to sustain and work on the technology, they will offer premium/paid services for users who would need such services.  Paid services include:

1) Offering of a premium version of the software. While the software itself is open source, there will be enhancements into it which will be licensed as proprietary. The basic version is often times useful and can be used for humanitarian cases (in the case of DPGs), while the proprietary version would be used in instances where income can be generated. 

2) Another model is to offer support services. The technology itself is free, but given the timely need to set it up and make it work, there are some clients who would need added support on top of the usual community of practice support. 

**Partner with Academic Institutions**. Many of the Digital Public goods were initially developed in the academe, and given this strong relationship there are instances where the technology will remain part of academe. This can be done where the technology is a critical component of a university curriculum (i.e. the HISP model for DHIS2) or that the technology is a critical part of the research component of an institute (i.e. MOSIP in IIIB) that it becomes more logical that the technology stays within the academe. 

## From OSTs to DPGs

As stated early in this document, in the Philippine context, most of the work done in the DPG domain is actually developed as open source technologies. It is important then that we identify how these OSTs can transition to be come DPGs as defined in:

[[Digital Public Goods Standard](https://digitalpublicgoods.net/standard/)](https://digitalpublicgoods.net/standard/)

1) Technologies should advance SDGs. This is the main difference between OSTs and DPGs. It is important that the technology is used for the attainment of SDGs. 

2) There should be sufficient documentation. One of the challenges faced by OSTs is the lack of community and documentation to allow others to expand and use the system,

3) There should be a clear mechanism on how data can be extracted easily.  DPGs are used to support the attainment of SDGs, and it is important that such can be monitored regularly. By making the data easily extractable it ensures that proper M&E ca be done on the DPG relative to attaining the SDGs. 

4) DPGs should adhere to best practices (as defined in the [[Principles of Digital Development](https://digitalprinciples.org/principles/)](https://digitalprinciples.org/principles/)) and locally to National Data [[privacy laws](https://www.privacy.gov.ph/data-privacy-act/)](https://www.privacy.gov.ph/data-privacy-act/)

5) The technology should be designed to prevent or do no harm.