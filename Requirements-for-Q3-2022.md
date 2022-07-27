# Overview of Use Cases

## Metabase

Following use cases are being implemented in Metabase during Q3 of 2022.

**1. Download individual charts as JPEG / CSV / PDF / XLSX -** As a user, I can download a particular chart / visualisation in the form of JPEG , CSV, PDF & XLSX so that I can refer to it at different places.

**2. Download tables as XLS with conditional formatting -** As a user, I can download a tabular visualisation in the form of XLSX along with conditional formatting (in case it's present in the visualisation) so that I can refer to it at different places.

**3. Alignment of filters for mobile responsiveness -** As a user, I can use the dashboards on my phone and apply any filters without any difficulty.

**4. Conditional formatting of text in big number visualisation -** As a user, I can apply conditional formatting for text while creating a big number visualisation.

## Custom Dashboard

Following use cases are being implemented using a custom dashboard during Q3 of 2022.

**1. Download dashboard as JPEG / PDF -** As a user, I can download the entire dashboard in the form of JPEG & PDF so that I can refer to it at different places.

**2. Tabs within a dashboard -** As a user, I can switch between tabs on the dashboard in order to view different data points.

**3. Login-based filtering of district / block / cluster -** As a user, I see pre-selected geographical filters (District, Block & Cluster) in the dashboard based on my login credentials so that I can directly see the relevant data points.

**4. Linking dashboards to multiple KPIs -** As a user, I see multiple KPIs and while clicking on them, I get redirected to respective dashboards to look at the relevant data points.

**5. Embedding & zooming into a map with markers -** As a user, I see a map visualisation which I can zoom into with colorful markers based on data points across the geography.

***

# Details of Use Cases

## Metabase

### 1. Download individual charts as JPEG / CSV / PDF / XLSX

As a user, I can download a particular chart / visualisation in the form of JPEG , CSV, PDF & XLSX so that I can refer to it at different places.

#### User Stories

1. User opens a particular dashboard.

2. User sees a download button on each chart.

3. User clicks on the download button and sees options - .pdf, .jpeg, .csv, .xlsx

4. User selects any option to download the chart in a specific format.

#### Corner Cases

1. If a user chooses .pdf or .jpeg, only the chart / data visible on the screen is downloaded.

2. If a user chooses .csv or .xlsx, all the data which the chart is based on is downloaded.

![image](https://user-images.githubusercontent.com/96038973/179497351-c4395613-88bf-4692-9d74-644448eb9ada.png)

![image](https://user-images.githubusercontent.com/96038973/179498144-7a863331-5446-477a-a54e-644077f66be3.png)

### 2. Download tables as XLS with conditional formatting 

As a user, I can download a tabular visualisation in the form of XLSX along with conditional formatting (in case it's present in the visualisation) so that I can refer to it at different places.

#### User Stories

1. User opens a particular dashboard.

2. User sees a download button on each chart.

3. User clicks on the download button on a tabular visualisation (with conditional formatting) and sees options - .pdf, .jpeg, .csv, .xlsx

4. User selects .xlsx. Post opening the downloaded file, the user sees that the file also has conditional formatting, as shown on the dashboard. Since .xlsx is being downloaded, all the data will be downloaded based on which the table is created.

### 3. Alignment of filters for mobile responsiveness 

As a user, I can use the dashboards on my phone and apply any filters without any difficulty.

Currently, there is an alignment issue with the filters on dashboards, when used on a mobile device. This issue has been showcased in the images attached below:

![image](https://user-images.githubusercontent.com/96038973/179507407-afd040e5-afa6-45ca-b737-f26f0bab39d6.png)

![image](https://user-images.githubusercontent.com/96038973/179507457-4afd42ad-1048-4b6a-a256-2b8bc2a91a9e.png)

This issue needs to be fixed for all kinds of mobile devices.

### 4. Conditional formatting of text in big number visualisation 

As a user, I can apply conditional formatting for text while creating a big number visualisation.

#### User Stories

1. User asks a question and chooses to create the Big Number Visualisation.

2. User clicks on 'Settings' on the side menubar.

3. User chooses different conditions and then sets a color if the text meets the condition.

![image](https://user-images.githubusercontent.com/96038973/180779054-bf403f3a-1091-43b9-9b1c-0d6a8da27773.png)
![image](https://user-images.githubusercontent.com/96038973/180779124-47a57d2b-2cb2-4b21-b202-eab13be3a295.png)

## Custom Dashboard

### 1. Download dashboard as JPEG / PDF

As a user, I can download the entire dashboard in the form of JPEG & PDF so that I can refer to it at different places.

#### User Stories

1. User opens the dashboard and selects the relevant filters.

2. User clicks on the download button at the top right corner of the dashboard and chooses to download in PDF / JPEG Formats.

![image](https://user-images.githubusercontent.com/96038973/179509154-1e06e3c0-180b-4e73-a4b5-64a5f7a42929.png)

Mockups for entire dashboard - [Link](https://www.figma.com/file/2mrK44jdyzwlsTbvq8gpub/Integrated-DB-Wireframes-(Copy)?node-id=0%3A1)

### 2. Tabs within a dashboard

As a user, I can switch between tabs on the dashboard in order to view different data points.

#### User Stories

1. User opens the dashboard.

2. User clicks on particular tabs to switch between different data points.

![image](https://user-images.githubusercontent.com/96038973/179509608-9106139e-c81e-43ce-a132-eb25d943b021.png)

Mockups for entire dashboard - [Link](https://www.figma.com/file/2mrK44jdyzwlsTbvq8gpub/Integrated-DB-Wireframes-(Copy)?node-id=0%3A1)

### 3. Login-based filtering of district / block / cluster

As a user, I see pre-selected geographical filters (District, Block & Cluster) in the dashboard based on my login credentials so that I can directly see the relevant data points.

#### User Stories

1. User opens the dashboard and logs into it.

2. User sees pre-selected filters for district, block & cluster based on the login.

![image](https://user-images.githubusercontent.com/96038973/179510112-f98070a1-3a01-4812-a457-0e6e76be339d.png)

![image](https://user-images.githubusercontent.com/96038973/179510197-d6b02c38-878f-4edb-96a3-193e23431a65.png)

Mockups for entire dashboard - [Link](https://www.figma.com/file/2mrK44jdyzwlsTbvq8gpub/Integrated-DB-Wireframes-(Copy)?node-id=0%3A1)

### 4. Linking dashboards to multiple KPIs 

As a user, I see multiple KPIs and while clicking on them, I get redirected to respective dashboards to look at the relevant data points.

#### User Stories

1. User opens the dashboard and logs into it.

2. User clicks on 'View Detailed Dashboard'.

3. User selects the KPIs that he / she wants to look at. 

4. The respective dashboard opens up.

![image](https://user-images.githubusercontent.com/96038973/179510705-73e436ac-f597-41d5-b303-96610b23b569.png)

![image](https://user-images.githubusercontent.com/96038973/179510736-1dc941a8-1030-4f32-b18a-6c8844531480.png)

![image](https://user-images.githubusercontent.com/96038973/179510779-9e9bf822-0ec8-4f3e-9eb4-b600f6ec35be.png)

![image](https://user-images.githubusercontent.com/96038973/179510808-d59a62c8-eea8-4b73-83c4-c2a9a5d6fa7a.png)

![image](https://user-images.githubusercontent.com/96038973/179510850-89ddb9f9-375a-4d5a-a0bb-6a7035513b9b.png)

Mockups for entire dashboard - [Link](https://www.figma.com/file/2mrK44jdyzwlsTbvq8gpub/Integrated-DB-Wireframes-(Copy)?node-id=0%3A1)

### 5. Embedding & zooming into a map with markers 

As a user, I see a map visualisation which I can zoom into with colorful markers based on data points across the geography.

#### User Stories

1. User opens the dashboard and logs into it.

2. User sees a map visualisation with colorful markers based on certain data points.

![image](https://user-images.githubusercontent.com/96038973/179511151-36c78f2d-53a1-4b50-9715-f28fcf16628a.png)

The following implementation can be leveraged for this use case:

1. https://github.com/metabase/metabase/pull/3706
2. https://leaflet.github.io/Leaflet.markercluster/example/marker-clustering-realworld.388.html
3. https://leaflet.github.io/Leaflet.markercluster/