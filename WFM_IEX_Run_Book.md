# WFM IEX Run Book

Introduction

Purpose: The purpose of this document is to outline the current state of the IEX/WFM platform in relation to upstream and downstream applications and interfaces as well as Vendor incident escalations (Page 10).

The IEX/WFM platform is a workforce management, strategic planning and performance management solution for contact centers with a desktop client for supervisors and administrators, and a WebStation component for both agents and supervisors.

Intended Audience: The document is written for the operational support team that will be responsible for the configuration and ongoing support of the WFM IEX platform.

Configuration

Current Version

Server Versions:	UHC and Optum: 8.1.2.0

Client Versions:	UHC and Optum: 8.1.2.0

Client installs are available from

System Description

Each Instance of IEX is built as a Standalone single tenanted platform. It comprises of Production Environment and a Stage/QA environment built out identically. Both the WFM UHC and WFM Optum instances are now running on the cloud environment supported by the vendor NICE.

There are two ways to access the application, WebStation via the dedicated web URL and the RCP Client (for supervisors/Administrators only).

RCP Client Configuration

Supervisor WebStation URL’s:

Disaster Recovery Plan

Other Disaster Recovery documentation available here

WFM Instances

There are 3 standalone instances of IEX:

Server Names, Functions and IP Addresses

Both WFM UHC and Optum are now utilizing the cloud environment supported by NICE. A replicated database server for business reporting purposes is currently being maintained by the support team

Note: An up-to-date server listing can be found on the Team’s SharePoint Page: IEX Server List

Server and Assigned Component List

Key Services:

Dedicated Webserver

Nice-httpd

Application Servers

GenericRTA

AvayaCMS

WFM Application

Network Diagram

Server Architecture Overview

IEX WFM Interaction

Security/PEX

PEX required for the SQL system user ID’s for application and NICE engineers.

This login id’s can be found on OMNI WFO Team’s SharePoint site under IEX

REM-37932

REM-37919

Operational Support

OMNI WFM UHC and OMNI WFM OPTUM Application Support Plan

1. Introduction

Purpose: Define the support structure for the OMNI WFM UHC and OMNI WFM OPTUM, including responsibilities of OMNICHANNEL_WFO_SUPPORT and OmniChannel_WFO-All teams.

Scope: Covers incident management, service requests, problem resolution, and escalation procedures.

2. Application Overview

Application Name: OMNI WFM UHC and OMNI WFM OPTUM

Function: Workforce Management tool used for forecasting, scheduling, and adherence tracking.

Users: Operations teams, workforce analysts, and management.

3. Support Levels Overview

A. OMNICHANNEL_WFO_SUPPORT

Primary Role: Handle user-reported issues, perform initial troubleshooting, and resolve known issues.

Team: IT Operations / Application Support Analysts

Responsibilities:

Monitor application health and alerts.

Respond to incidents and service requests.

Perform basic configuration and data corrections.

Escalate unresolved issues to WFO.

Maintain knowledge base articles and SOPs. (Team can maintain KB’s and submit service requests, with approval still required from the SLO’s)

B. OmniWFO_WFM

Primary Role: Provide advanced troubleshooting, code-level analysis, and work with vendors or development teams.

Team: Engineering / Development / Vendor Support

Responsibilities:

Investigate and resolve complex issues.

Perform root cause analysis.

Deploy patches/fixes and updates.

Collaborate with NICE IEX vendor if needed.

Provide guidance to Omnichannel_WFO_Support team.

4. Incident Management Process

5. Escalation Matrix

6. Tools & Access

Monitoring Tools: Splunk, Eggplant, Grafana

Ticketing System: ServiceNow

Knowledge Base: ServiceNow

Vendor Portal: NICE Support Portal (Wiser)

7. Training & Documentation

L2 team trained on IEX UI, common issues, and SOPs.

L3 team trained on backend architecture, integrations, and vendor coordination

8. Continuous Improvement

Regular feedback loops between L2 and L3.

Post-incident reviews and RCA documentation.

Updates to SOPs and KB based on learnings and trending issues.

Process for Opening NICE Cases

Incident should have been opened on ServiceNow by Customer

Use the current Sprints User Story Task in Rally

If need to engage NICE go to https://niceprod.service-now.com/csm and login. Once logged in, select ‘Contact Support’ and then ‘I’m experiencing a problem’ to open a new case

Once all details are added, click Submit.

To enable other individuals to receive updates on the case, open the case and type in the name of the person to include in the search field under external list, and then save.

Incident Management - Process for Opening a War Room

All IEX Instances are P2 Applications.

Requirements for a War Room: 50% impact to VBF 1, 2 or 3

Incident needs to be created in ServiceNow

Update incident with servers of affected instance

Call 1-888-848-3375 and select option 4 for Incident Management

They will use this Incident to create a P2 Ticket

Contact NICE Technical Account Manager via Federated NICE Teams and call: Andres Perez +57 300 7050265

VBF’s for WFM UHC and WFM Optum below:

Incident Management will provide the P2 ticket number and hand off to TCC.

TCC will send out Alert email to support team with details of Incident and Microsoft Teams meeting invite for war room.

Change Management - Process for Opening Changes

Log into ServiceNow

Create New Change

Type: Standard

Assignment group: CCS_Platform_Operations (CHG)

Short Description:  Example: WFO_WFM requiring restart to upgrade to IEX version 6.4.3.17

Description: IEX Upgrade to apply hotfix xx.xx.xxxxx to resolve ……

Fill in Risk Assessment Tab

Update Affected Cis – Note: enter all servers in affected Instance of IEX if applicable

Fill in Risk Calculation Tab

Fill in Planning Tab

Fill in Security Analysis Tab

Save Change

Mark Impacted Services

Request Approval

Save Change

Troubleshooting and Maintenance

To resend ACD/interval files from ECG, identify the correct ECG Configuration Number

How to Verify Historical/Intraday:

Launch Workforce Management.

Login using the master login

Select Operations Manager tab

Double-click on Intraday

Click on CTs tab on the bottom of the Selector tab

Double-click on any of the CTs under the Selector tab. Note: affected CT should be reported on Incident

This is an example of 3 different situations that can occur in Intraday. Before 7am shows zero calls, this is normal as they are closed at this time. Normally functioning intraday during business hours show numbers in Actual received, Handled actual and Handled actual %. If there are issues with CMS historical files not posting, then it will look like the 11am line. In this case, this screenshot is taken before those files have become available, so this is normal.

If the business is reporting missing Intraday, please check to see if there are numbers in Intra received first. If there are no numbers or you get a message such as No active forecast, then the business needs to run a forecast for that CT

Historical/ACD File Monitoring

Blue Prod: Customer 1 - UHC

Orange Prod: Customer 1 - Optum, Customer 2 - Shared

NICE EFT

NDE

Service Restarts/Reboots

With the WFM migration to the cloud environment, all restarts and server reboots are now supported by NICE. If non-urgent restarts are required, this will follow the usual change management process and a case will need to be opened with NICE to coordinate and schedule the restarts after business hours.

For P2 issues requiring an immediate restart of services, the escalation process for a P2 ticket will be followed and a critical case needs to be opened with NICE with the war room details if available.

WFM Instances: WFM Instances.xlsx

WFM instance details with corresponding ACD details

Gplus Server List: UHG IEX Servers GPlus Adds.xlsx

List of GPlus servers for ACDs 54, 55, 75, & 85

Ongoing Customer Support

Contact Information

NICE Contacts

Nice Technical Account Manager (TAM):

Contact Name:	Marie Davis

Email:			Marie.Davis@nice.com

WFM Admins per Instance

Document History

Instance | Prod | Stage

--- | --- | ---

UHC | https://uhc-wfm.nicecloudsvc.com/wfm | https://uhc-wfm.nicecloudsvc-stg1.com/wfm

Optum | https://optum-wfm.nicecloudsvc.com/wfm | https://optum-wfm.nicecloudsvc-stg1.com/wfm

Shared | https://uhg-shared-wfm.nicecloudsvc.com/wfm | https://uhg-shared-wfm.nicecloudsvc-stg1.com/wfm

OptumServe | https://uhg-optumserve-wfm.nicecloudsvc.com | https://uhg-optumserve-wfm.nicecloudsvc-stg1.com

ServiceNow CI ID | ServiceNow CI Name | IEX Instance

--- | --- | ---

CI10135668 | WFM OPTUM | Optum

CI10135668 | WFM OPTUM | Shared

CI60030415 | WFM UHC | UHC

Replicated SQL Servers | Replicated SQL Servers | Replicated SQL Servers | Replicated SQL Servers | Replicated SQL Servers | Replicated SQL Servers | Replicated SQL Servers | Replicated SQL Servers

--- | --- | --- | --- | --- | --- | --- | ---

PROD | SQL 2019 | Prod Cluster | wp000147463CLS | 10.50.33.252 | Windows 2019 | VM | Elk River

PROD | SQL 2019 | Node 1 | wp000147462 | 10.48.154.137 | Windows 2019 | VM | Elk River

PROD | SQL 2019 | Node 2 | wp000147463 | 10.50.33.252 | Windows 2019 | VM | Elk River

PROD | SQL 2019 | Reporting Node | wp000147464 | 10.201.50.125 | Windows 2019 | VM | Elk River

STAGE | SQL 2019 | Stage | wn000191922 | 10.29.242.122 | Windows 2019 | VM | Chaska

Issue Category | Escalation Path

--- | ---

Database | Reach out to OMNI WFM if related to NDE. For OnPrem database, reach out to OMNI Platform Database

RTA Issues | Reach out to NICE / open a case / notify OMNI WFM

Secure | Reach out to OMNI WFM

Webstation and RCP | Reach out to NICE / open a case / notify OMNI WFM

Add MU | Submit NICE request for server-based SmartSyncs, reassign request to OMNI WFM for API-based SmartSyncs

Historical ECG / EFT | L2 can resend files via ECG / contact OMNI WFM for EFT upload or reprocessing

Schedules/Time off Groups (TOG) | Reassign the ticket to OMNI WFM

SmartSync | L2 has access to resend files in ECG, submit requests in NICE Portal for new MU’s. Reassign tickets to OMNI WFM for API-based SmartSync.

Reports | Document and reach out to NICE

Monitoring Alerts | Reach out to NICE / open a case / notify OMNI WFM

Step | Description

--- | ---

1 | User reports issue via ticketing system (ServiceNow)

2 | OMNICHANNEL_WFO_SUPPORT triages and attempts resolution

3 | If unresolved, OMNICHANNEL_WFO_SUPPORT escalates to OMNIWFO_WFM with detailed findings and logs if applicable

4 | OMNIWFO_WFM investigates and resolves or coordinates with vendor

5 | Resolution is communicated back to user and ticket is closed

Severity | Description | Response Time | Escalation Path

--- | --- | --- | ---

Sev 1 | Major outage, business impact | 1hour | L2 → L3 → Vendor

Sev 2 | Partial functionality loss | 2 hours | L2 → L3

Sev 3 | Minor issue, workaround available | 4 hours | L2

Sev 4 | General inquiry or request | 5 Days | L2

Customer | United Health Group

--- | ---

Solution | NICE IEX WFM

Instance | Select correct instance

Impact | Low, Medium, High, Critical

Functionality | 

Repeated Issue | Yes/No

Description | Include Server List of affected environment and description of problem

VBF NAME | VBF Description | Impact %

--- | --- | ---

Advocate Real Time Adherence | Visibility of what advocates are doing versus what they are scheduled for. Impact: No visibility into advocate presence states. | 25%

Multi-Contact Intraday-(Enterprise Performance Real Time) | Provides visibility as to overall performance of CTs/skills in real time. Impact: Inability to see CT level stats, understand trend at interval level and adjust staffing based on changes in volume and/or AHT performance. | 25%

Agent Web station | Allows advocate to view their schedules. Impact: Advocates inability to login or view Web station to understand changes to schedule real-time and ensure adherence to schedule. | 25%

RCP Client | Allows users to perform critical business functions (ie. update schedules, view RTA, Intraday) via the RCP desktop client. Impact: Inability to make changes within the client, limited ability to support changing business need real-time. | 25%

CONFIG ID | WFM Instance | Source | Destination | SFTP PATH | New ECG #

--- | --- | --- | --- | --- | ---

22641 | Optum | Avaya - Orange Node 1 Prod | WFM UHC DMZ | /acd/customer1/1 | 23730

224VG | UHC | Avaya - Blue Node 1 PROD | WFM UHC DMZ | /acd/customer1/1 | 23730

225A4 | UHC | Avaya - Blue Node 14 Prod | WFM UHC DMZ | /acd/customer1/14 | 23793

225H3 | UHC | Avaya - Blue Node 16 Prod | WFM UHC DMZ | /acd/customer1/16 | 23797

225DZ | UHC | Avaya - Blue Node 19 Prod | WFM UHC DMZ | /acd/customer1/19 | 23792

225ET | UHC | Avaya - Blue Node 2 Prod | WFM UHC DMZ | /acd/customer1/2 | 23796

236DW | UHC | Genesys i3 (ACD 40) | WFM UHC DMZ | /acd/customer1/40 | 12NUM

225RT | Optum | GPLUS (Optum-55) Prod | WFM OPTUM DMZ | /acd/customer1/55 | 23736

2261C | Optum | GPLUS Optum (55) STAGE | WFM OPTUM DMZ | /acd/customer1/55 | 23737

2250B | UHC | GPLUS - Blue STAGE | WFM UHC DMZ | /acd/customer1/55 | 23J6E

2341F | UHC | GenesysCloud PROD (65) | UHC BLUE | /acd/customer1/65 | 12NYR

225EU | UHC | Avaya - Blue Node 7 Prod | WFM UHC DMZ | /acd/customer1/7 | 23795

225RM | Optum | GPLUS (Optum2-75) Prod | WFM OPTUM DMZ | /acd/customer1/75 | 23731

2261D | Optum | GPLUS OPTUM2 (75) STAGE | WFM OPTUM DMZ | /acd/customer1/75 | 23734

22RDN | UHC | GPLUS CL3 GREEN PROD | WFM UHC PROD | /acd/customer1/85 | 2379U

22NXF | UHC | GPLUS CL3 GREEN STAGE | WFM UHC STAGE | /acd/customer1/85 | 2379V

22TN2 | Optum | LivePerson PROD (91) | OPTUMRX | /acd/customer1/91 | 2384X

21BDT | UHC | Five9 - UHC UHOne Prod 92 | WFM UHC DMZ | /acd/customer1/92 | 237NJ

22UCZ | Optum | LivePerson PROD (92) | Financial | /acd/customer1/92 | 23R3M

222MJ | UHC | Five9 - USHealth Prod 93 | NICE IEX | /acd/customer1/93 | 12NXM

22TJP | UHC | LivePerson PROD (96) | Provider | /acd/customer1/96 | 2384S

2372S | UHC | PureConnect (ACD 50) | WFM OPTUM NAS | /acd/customer2/50 | 23J6C

229NZ | Optum | CXone_OPES (95)STAGE BU_4604145 | CXone Alpha | /BU_4604145 | 236BH

229RP | Optum | CXone_OPES (95) PROD BU_4604145 | CXone Alpha | /BU_4604145 | 236BH

22E1Y | UHC | CXone Alpha PROD (95) BU_4604145 | CXone Alpha | /BU_4604145 | 236BH

22UZH | UHC | CXone STAGE (95) BU_4604145 | WFM_UHC Staging | /BU_4604145 | 236BH

229KY | Shared | CXone_Solutran PROD (99) BU_4605208 | CXone GAMMA | /BU_4605208 | 236BJ

232W9 | UHC | CXone PROD (99) BU_4605208 | CXone GAMMA Blue | /BU_4605208 | 236BJ

232ZP | Optum | CXone STAGE (99) BU_4607255 | CXone | /BU_4605208 | 235UP

232ZR | Optum | CXone PROD (99) BU_4604751 | CXone | /BU_4605208 | 236BJ

22VHM | UHC | CXone PROD (97) BU_4607255 | CXone Delta Blue | /BU_4607255 | 235UP

22VHR | Optum | CXone  PROD (98) BU_4607255 | CXone Delta | /BU_4607255 | 235UP

22VHS | Optum | CXone STAGE (98) BU_4607255 | CXone Delta | /BU_4607255 | 235UP

224HV | UHC | GPLUS - Blue PROD | WFM UHC DMZ | \acd\customer1\55 | 23794

22KSD | Optum | SS Exports AdherenceOCC | Optum Care Contact Center | \exports\customer1\AdherenceOCC | 23F14

22MYW | Optum | SS Export ctResults  ERM Thor/Snowflake | ERM THOR | \exports\customer1\CTResults | 23F1M

22R72 | Optum | SS Export ERM Thor/Snowflake | ERM THOR | \exports\customer1\CTResults | 23F1M

235XP | Optum | SS Export agtAdhSumm/AgtAdhAttrSumm | SDE Reporting | \smartsync\exports\customer1\Adherence | 24K7H

115JG | UHC | Aegis exports. | aegis | \smartsync\exports\customer1\Aegis | 23AT0

22J9E | Optum | SS Export ADH Summary (Daily) | Optum360 | \smartsync\exports\customer1\agent\daily | 24SB4

22J9E | Optum | SS Export ADH Summary (Weekend | Optum360 | \smartsync\exports\customer1\agent\weekend | 24P0A

N/A | UHC | Export SS SSDE agt_exports | UHC NAS | \smartsync\exports\customer1\agt_exports | 23AK3

N/A | UHC | Custom Activity 7.2.2 Alorica - Agent Activity Detail | UHC NAS | \smartsync\exports\customer1\Alorica | 23J3K

N/A | UHC | Custom Activity 7.2.2 Alorica - Agent Adherence Summary | UHC NAS | \smartsync\exports\customer1\Alorica | 23J3K

N/A | UHC | Custom Activity 7.2.2 Alorica - Agent Info | UHC NAS | \smartsync\exports\customer1\Alorica | 23J3K

N/A | UHC | Custom Activity 7.2.2 Alorica - Agent Schedule Detail | UHC NAS | \smartsync\exports\customer1\Alorica | 23J3K

N/A | UHC | Custom Activity 7.2.2 Alorica - CT Active Forecast | UHC NAS | \smartsync\exports\customer1\Alorica | 23J3K

N/A | UHC | Custom Activity 7.2.2 Alorica - CT Results | UHC NAS | \smartsync\exports\customer1\Alorica | 23J3K

N/A | UHC | WFM UHC UMR amr_time export SS | BLUE DMZ NAS | \smartsync\exports\customer1\amr_time | 237MD

N/A | Optum | T1-SS-BH_mymetrics | Optum NAS | \smartsync\exports\customer1\BH_mymetrics | 2382C

210EJ | UHC | Export SS SSDE ctActiveForecast, ctResults | UHC datalake | \smartsync\exports\customer1\ccno_score | 23AKX

N/A | Optum | T1-SS Centerbridge | Optum NAS | \smartsync\exports\customer1\centerbridge | 24PNY

22KK7 | Optum | Export SS Optum Clinical | OPTUM Clinical | \smartsync\exports\customer1\clinical | 2382F

22MJ2 | Optum | SS Export agtschdDet and agtAdhSumm | Concentrix | \smartsync\exports\customer1\Concentrix | 23FT8

21GE5 | UHC | UHC Export SS Concentrix | Concentrix | \smartsync\exports\customer1\concentrix\ | 23AYW

21SHV | Optum | SS Export Schedules | Convey Health Solutions | \smartsync\exports\customer1\convey | 23FSM

22JSF | Optum | SS Export Adh | DSDA | \smartsync\exports\customer1\DSDA | 2382E

N/A | UHC | WFM UHC UMR fsaclm export SS | BLUE DMZ NAS | \smartsync\exports\customer1\fsaclm | 237M6

N/A | Optum | T1-SS-HMS_mymetrics | Optum NAS | \smartsync\exports\customer1\HMS_mymetrics | 23NCC

232BM | UHC | UHC Export SS IBEX | IBEX | \smartsync\exports\customer1\Ibex | 23FUR

N/A | UHC | UHC Export SS iDash | UHC NAS | \smartsync\exports\customer1\iDash | 23AFP

22HZF | Optum | iex-mhd Export SS | My Health Direct MHD | \smartsync\exports\customer1\iex-mhd | 23SJ3

N/A | UHC | Export SS SSDE Insight | UHC NAS | \smartsync\exports\customer1\Insight | 12NZ4

N/A | Optum | T1-SS insight | Optum NAS | \smartsync\exports\customer1\Insight | 24PNX

12NJ8 | UHC | Copy of UHC insight agentInfo export sent to Qulatrics. | Qualtrics | \smartsync\exports\customer1\Insight | 23EYX

N/A | UHC | Export SS SSDE mymetrics agentInfo | UHC NAS | \smartsync\exports\customer1\mymetrics | 23F07

N/A | UHC | Export SSDE mymetrics grps1_2 | UHC NAS | \smartsync\exports\customer1\mymetrics | 23F07

N/A | UHC | Export SSDE mymetrics TERM agentinfo | UHC NAS | \smartsync\exports\customer1\mymetricsTermagentInfo | 23JAP

N/A | UHC | Export SSDE mymetrics TERM agentinfo (1245AM) | UHC NAS | \smartsync\exports\customer1\mymetricsTermagentInfo | 23JAP

N/A | UHC | Custom Activity 7.2.2 NOC agentInfo | UHC NAS | \smartsync\exports\customer1\NOC | 23DVX

N/A | UHC | Custom Activity 7.2.2 NOC Export - Weekly Schedule Detail | UHC NAS | \smartsync\exports\customer1\NOC | 23DY9

N/A | UHC | Custom Activity 7.2.2 NOC Export - Daily Schedule Detail | UHC NAS | \smartsync\exports\customer1\NOC | 23DVT

22JC7 | UHC | UHC Export SS Omega | Omega | \smartsync\exports\customer1\Omega | 238AA

22CMJ | UHC | Export SS OmniCare 365 | OmniCare365 | \smartsync\exports\customer1\OmniCare365 | 23P14

N/A | Optum | T1-SS-OptumRx_mymetrics | Optum NAS | \smartsync\exports\customer1\OptumRX_mymetrics | 23NCE

11WYE | UHC | Payroll Exports | AllSec | \smartsync\exports\customer1\payroll | 23AZV

22J1B | Optum | Payroll Exports | AllSec | \smartsync\exports\customer1\payroll | 23FUC

N/A | Optum | T1-SS Pulse | Optum NAS | \smartsync\exports\customer1\pulse\AgentAdherencebyAttributeSummary5day | 24KBT

N/A | Optum | T1-SS Pulse | Optum NAS | \smartsync\exports\customer1\pulse\AgentScheduleSummary14day | 24KBX

N/A | Optum | T1-SSDE rtam | Optum NAS | \smartsync\exports\customer1\rtam | 23BZ3

N/A | Optum | T1-SSDE rtam_obh2 | Optum NAS | \smartsync\exports\customer1\rtam_obh2 | 23JAJ

N/A | Optum | T1-SSDE rtam_orx | Optum NAS | \smartsync\exports\customer1\rtam_orx | 23C0N

N/A | UHC | Export SSDE shrink | UHC NAS | \smartsync\exports\customer1\shrink | 23K1F

N/A | UHC | WFM UHC SMRT export SS | BLUE DMZ NAS | \smartsync\exports\customer1\SMRT | 237KP

N/A | UHC | WFM UHC SMRT export SS | BLUE DMZ NAS | \smartsync\exports\customer1\SMRT | 237KP

N/A | UHC | WFM UHC SMRT export SS | BLUE DMZ NAS | \smartsync\exports\customer1\SMRT | 237KP

N/A | UHC | WFM UHC SMRT export SS | BLUE DMZ NAS | \smartsync\exports\customer1\SMRT | 237KP

22J1D | Optum | teleperformance Export SS | Teleperformance | \smartsync\exports\customer1\Teleperformance | 23EBD

20RO7 | UHC | SS Exports for teletech | Teletech | \smartsync\exports\customer1\TLT | 23FU1

22UGG | Optum | SS Export Vacation Summary | Optum Automation | \smartsync\exports\customer1\vacationsummary | 23RA6

N/A | Optum | T3 - SSDE MyMetrics | Optum NAS | \smartsync\exports\customer2\mymetrics | 2384B

2380X | Shared | Payroll Exports | AllSec | \smartsync\exports\customer2\payroll | 23A7W

235XP | Optum | Export SS Adherence | ERM THOR | \smartsync\exports\customer2\sde_reporting | 24K97

1119B | UHC | SS Import aegis schedules | IEX BenOps (Telesales) | \smartsync\imports\customer1\Aegis\schedules | 12NZV

228P5 | UHC | Telesales | WFM UHC | \smartsync\imports\customer1\agent | 228P5

121CW | Optum | SS Import Schedules from Alorica | OptumRX | \smartsync\imports\customer1\alorica | 237U2

231F3 | Optum | SS Import Anaplan Forecast | WFM Optum | \smartsync\imports\customer1\ANAforecast | 23823

11YCZ | UHC | Sales Operations - sends kill file | WFM UHC Prod | \smartsync\imports\customer1\c3\schedules | 23A8T

22X36 | UHC | Import SS Concentrix | UHC WFM | \smartsync\imports\customer1\Concentrix | 12NZZ

22X0J | Optum | SS Import Concentrix schedules | Optum WFM | \smartsync\imports\customer1\Concentrix | 22X0J

22HDE | Optum | Peoplesoft (GSS) | WFM Optum | \smartsync\imports\customer1\gss | 12NW3

234M7 | Optum | SS Import Teletech Rally Agent Changes | WFM Optum | \smartsync\imports\customer1\rally_teletech\agents | 2398P

234AS | Optum | Rally_TTEC Schedule Import files | WFM Optum | \smartsync\imports\customer1\rally_teletech\schedules | 234AS

22Y4Z | Optum | SS Import Results Schedules | Optum | \smartsync\imports\customer1\Results\schedules | 237TH

21PFS | UHC | SS Import Broadpath schedules | IEX BenOps Telesales | \smartsync\imports\customer1\sched-broadpath\ | 23J90

11PZB | UHC | Teletech | WFM UHC Telesales | \smartsync\imports\customer1\sched-teletech | 23P3Y

1268R | Optum | Teletech Import Schedules | OptumRX | \smartsync\imports\customer1\teletech\agents | 23P3X

2216D | Optum | WFM Optum - transfer files from teletech\schedules\backup | Teletech | \smartsync\imports\customer1\teletech\backup | 23FSZ

11M2G | UHC | SS Import teletech schedules | WFM UHC Blue | \smartsync\imports\customer1\teletech\schedules | 23NYP

126PD | Optum | SS Import Schedules from Teletech | OptumRX | \smartsync\imports\customer1\teletech\schedules | 23NYK

11ZVG | UHC | Teletech Import Schedules | WFM UHC Blue | \smartsync\imports\customer1\teletech\schedules\backup | 12NYT

1211B | UHC | SS Teletech(Telsales) schedules -  Export SS | Teletech | \smartsync\imports\customer1\teletech\schedules\backup | 23AXN

N/A | Optum | T1-SS Import West MU Opens | Optum NAS | \smartsync\imports\customer1\west | 24M28

22TKS | Shared | Peoplesoft | WFM Shared | \smartsync\imports\customer2\gss | 237X2

229E6 | UHC | LivePerson PROD (91) | WFM UHC | acd/customer1/91 | 2386Z

228PA | Shared | Pure Connect STAGE ACD 50 | WFM Shared | acd/customer2/50 | 237N7

N/A | UHC | Custom Activity 7.2 Forecast Import EI | UHC NAS | N/A | N/A

N/A | UHC | Custom Activity 7.2 Forecast Import MR | UHC NAS | N/A | N/A

N/A | UHC | Custom Activity 7.2 Forecast Import TS | UHC NAS | N/A | N/A

N/A | UHC | Custom Activity 7.2 Forecast Import UMR | UHC NAS | N/A | N/A

N/A | UHC | Custom Activity 7.2 Agent Import | UHC NAS | N/A | N/A

21CGF | UHC | Peoplesoft | BenOps IEX | smartsync\imports\customer1\peoplesoft | 237AH

11YQY | UHC | SS Import broadpath schedules to Sales Ops | Workforce Telesales |  | 24W6S

11YQY | UHC | SS Import teletech schedules to Sales Ops | Workforce Telesales |  | 24W6R

21CCN | UHC | Xfrs copied files for Jenny Screen | JennyScreen |  | 238N5
238N4

22V9U | UHC | Xfrs copied files for Jenny Screen | Jenny Screen pjsprod |  | 23PPE
23PPF

N/A | UHC | SS Import aegis schedules to Sales Ops | Sales Ops |  | 12NZB

22UCX | Optum | LivePerson STAGE (92) | Financial |  | 

22TJN | UHC | LivePerson STAGE (96) | Provider |  | 

22TN1 | Optum | LivePerson STAGE (91) | OPTUMRX |  | 

22TN4 | UHC | LivePerson STAGE (91) | Consumer |  | 

2311S | UHC | GensysCloud STAGE (65) | UHC |  | 

212NX | Optum | GSS - Stage | IEX Optum WFM |  | 

234JR | Shared | PureCloud NaviHealth (89) Stage | NaviHealth STAGE |  | 

Environment | SFTP User | SFTP Password | SFTP Address

--- | --- | --- | ---

UHC Staging |  |  | https://eft-use1.nicecloudsvc.com

Optum/Shared Staging |  |  | 

UHC Production |  |  | 

Optum/Shared Production |  |  | 

Environment | USERNAME | PASSWORD | URL

--- | --- | --- | ---

Orange Stage |  |  | https://optum-nde.nicecloudsvc-stg1.com

Orange Prod |  |  | https://optum-nde.nicecloudsvc.com

Blue Stage |  |  | https://uhc-nde.nicecloudsvc-stg1.com

Blue Prod |  |  | https://uhc-nde.nicecloudsvc.com

Instance | Contacts

--- | ---

UHC | Emily Westlund, Darian Lundgren, Antonio M Arellano, Jesus Castillo

Optum | Jessica Eickhorst, Thomas J Knappenberger, Tobiann Reinhard, Amber Garcia, Sydney Armstrong

Shared | Stephanie Leisinger, Clifford Carter, Amy Perkins, Tracy M Larson, Cliff Carter, Joseph Hawkins, Barbara Stetz, Carol Keitt-Mitchell, Voltaire Carlos, Tim Grunow, Romelia Hernandez, Susan Baker, James Schneider, Karen Kochanko

Version | Date | Comment | Updated By

--- | --- | --- | ---

1.0 | 6/14/2018 | IEX/WFM Draft | Todd Wieneke/Karan Morris

1.1 | 7/4/2018 | IEX/WFM Run Book | Karan Morris

1.2 | 7/6/18 | IEX WFM Run Book - updated | Karan Morris

1.3 | 8/30/18 | Updated ACD installers | Karan Morris

2.0 | 11/19/2024 | Cloud Migration Updates | Ron Logan/ Raph Cocson

2.1 | 12/19/2025 | Updated Software version. Added OptumServe details, Disaster Recovery details, L1/L2/L3 Support details. Removed Avaya troubleshooting. | Raph Cocson

 |  |  | 

 |  |  | 