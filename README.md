# Azure-Event-Hubs-CLDV6212

## Links to assist you

1. [Azure for Developers Second Edition](https://github.com/PacktPublishing/Azure-for-Developers-Second-Edition)
2. [Event Hubs](https://learn.microsoft.com/en-gb/azure/event-hubs/event-hubs-about)
3. [Event Hubs features and terminology](https://learn.microsoft.com/en-gb/azure/event-hubs/event-hubs-features)
4. [Event Hubs Quickstart](https://learn.microsoft.com/en-gb/azure/event-hubs/event-hubs-create)

## What is an Event Hub and how does it help you?

Let's just say you are building a full stack web application. You have an ASP.Net Core web application and an API (Application Program Interface) and you have chosen Azure as your cloud provider. Pretend you've built this web app for a large online retailer like Takealot and black Friday is just around the corner. Usually your site sees minimal traffic but on black Friday you are expecting around 10x the usual number of users. This means each database transaction will hit your DB all at once causing crashes, API failure and more. But with Event Hubs the API simply hands the payload over which accepts messages in milliseconds and immediately returns a 200 OK to the client. The actual write to SSMS happens in the background. Event Hubs in a nutshell act as a shock absorber allowing your database to pull messages, requests etc. at a more controlled pace. Event Hubs can also continue storing data if your database goes down. While you bring it back online your users can continue making requests. Lastly it enables real time analytics:
With Event Hubs: Event Hubs uses a Publish-Subscribe model with Consumer Groups. You can tap into the same stream of live inventory events with multiple independent systems simultaneously without touching SSMS:

- Consumer 1 (Worker Service): Batches events and writes them into SSMS for persistent record-keeping.

- Consumer 2 (Azure Stream Analytics): Analyzes stock movement in real-time to detect fraudulent scans or sudden stockouts and triggers instant alerts.

- Consumer 3 (Power BI / Dashboard): Renders live, moving charts of store activity as events flow past.

## Creating a resource group
1. Sign in to your Azure Portal and create a Resource Group.
2. Use Azure for Students, give your resource group an appropriate name (cldv6212-poe-rg, CLDV6212 Part 1).
   <img width="1863" height="882" alt="image" src="https://github.com/user-attachments/assets/96793731-20da-4717-9a86-f7db573bbbc8" />
   
3. Next you can hit Review and Create, no need to look at tags.
   <img width="1862" height="882" alt="image" src="https://github.com/user-attachments/assets/04778f72-cfbf-494a-b7f8-d5c201c55062" />
   
4. After you've hit create you should see this.
   <img width="1865" height="882" alt="image" src="https://github.com/user-attachments/assets/a8ecc820-940a-4aaf-929b-970c92f0dfa7" />
   
5. Now that you have successfully created a resource group you can start creating and deploying azure services.

## Creating an Event Hub Namespace in your resource group

1. Your next step will be hitting create within that resource group you created earlier.
   <img width="710" height="400" alt="image" src="https://github.com/user-attachments/assets/cc921e80-4f06-4216-89d4-f6f28f102f02" />
   
2. The next step is to search Event Hubs and create the resource.
   <img width="1862" height="882" alt="image" src="https://github.com/user-attachments/assets/69a13ced-1043-4f03-b125-372f8f00db76" />

3. Next you can hit create. Make sure to use South Africa North:
   <img width="1866" height="886" alt="image" src="https://github.com/user-attachments/assets/8aeac749-8f87-4ba8-886e-e28658a71bdf" />

   <img width="1862" height="880" alt="image" src="https://github.com/user-attachments/assets/811588bb-e828-46a5-a926-2a015b368123" />

   <img width="1865" height="885" alt="image" src="https://github.com/user-attachments/assets/b707badb-a12d-4448-8422-f7cba3b2b90e" />

   <img width="1862" height="882" alt="image" src="https://github.com/user-attachments/assets/286106cb-f77c-4fee-b563-363c539bc16c" />

   <img width="1865" height="882" alt="image" src="https://github.com/user-attachments/assets/ff8b1dce-f91b-4aa7-a1c1-5a254f53a085" />

4. Next hit "Go to Resource" and you should see this:
   <img width="1865" height="882" alt="image" src="https://github.com/user-attachments/assets/7f97d438-acda-4a29-8e65-bb67ea92549e" />

## Create an Event Hub

1. Next create the Event Hub in the Namespace.
   <img width="1865" height="882" alt="image" src="https://github.com/user-attachments/assets/09779534-b7b7-4533-9209-8b46003a44b6" />
   
   <img width="1862" height="881" alt="image" src="https://github.com/user-attachments/assets/c137d7d2-942a-4e24-a65b-9b7f77c38e47" />

2. After validation you can hit create:
   <img width="1862" height="880" alt="image" src="https://github.com/user-attachments/assets/32ee3189-aa6b-4125-9d05-a2bf3e3353c6" />

3. You should see this next:
   
   <img width="497" height="107" alt="image" src="https://github.com/user-attachments/assets/610643d5-7a75-437c-9e54-50b554272339" />










   










   
