This mini-guide walks through creating a patch sheet for your venue.

A **patch sheet** is used to provide with lighting techs with the information they need to set up their control surfaces to work with your venue in a clean and concise manner.

### If you are new, it can help immensely if you create the patch sheet at the same time you are patching the fixtures within Unity, as spreadsheet software can do a lot of the work for you, reducing errors and pain.

In this guide, we will use [Google Sheets](https://docs.google.com/spreadsheets/).

![image](https://user-images.githubusercontent.com/107726700/197841147-7471f5e2-e9c1-478a-ab39-fe480721a143.png)

Lets make a few changes to setup.

We'll make each universe a pair of two columns, one for the fixture, and the other for the channel number.
I'm going to merge the top two cells of the column to act as a header by navigating here.

![image](https://user-images.githubusercontent.com/107726700/197841442-fd06296d-e1e6-4352-b455-4d83c2e405f7.png)

![image](https://user-images.githubusercontent.com/107726700/197841660-ac5b6764-3bd0-462c-83e1-2fa742ea4eaf.png)

Lets also apply some formatting for the rows.
Select the first cell in the column for the DMX channel values, and navigate here.

![image](https://user-images.githubusercontent.com/107726700/197841945-881750b3-47d3-42a2-a31e-c322229c1270.png)

![image](https://user-images.githubusercontent.com/107726700/197842134-58f87e43-4c1b-437c-be71-cb845bec1e0e.png)

Entering `"CH"###` will result in `CH1` being formatted from only `1`.
### This is critical, as having cells contain numbers and no letters allow use of extremely helpful pattern fill features.

In fact, lets put in 1 now, as all universes will begin with that value. Lets also copy it down the entire column to set the formatting of those cells too.

![image](https://user-images.githubusercontent.com/107726700/197849272-1e19be52-29f6-487a-b4d2-8be175e41337.png)
![image](https://user-images.githubusercontent.com/107726700/197849286-2b5db88b-7e38-402f-8f22-d6a45090912a.png)
![image](https://user-images.githubusercontent.com/107726700/197849292-13b6d50f-5c06-4735-b070-1988ff121ebf.png)
![image](https://user-images.githubusercontent.com/107726700/197849299-93fcea9d-b574-431e-a92e-28820c4a5c4b.png)

### Lets say that for this example venue, we need to patch:
- 10 moving spot
- 16 par lights
- 2 lasers

We'll start by getting the channel count of a moving spot: **13**

The address of our second fixture will be that of the first fixture plus its channel count, so our second moving head will be address 1 + 13 = **14**.

By selecting these first two values and using the fill handle, we can get the channel values for the rest of our moving spot fixtures automatically.

![image](https://user-images.githubusercontent.com/107726700/197849869-9c0423a0-49f6-4479-80d2-75e4eb38afae.png)
![image](https://user-images.githubusercontent.com/107726700/197849730-4d19ee4e-1e84-435f-a847-e4c81e8a7490.png)
![image](https://user-images.githubusercontent.com/107726700/197849739-25acf6b6-d94b-4cec-b641-b38f113a7d02.png)
![image](https://user-images.githubusercontent.com/107726700/197849749-b7599550-46b3-4492-9c99-76ae1899d45e.png)

Lets now fill in the other column with the fixture name. Ideally, you would name them based on their position, (ie. "Overhead MWash 3", "Rear-Left Laser") but for this guide they will just be named sequentially.

![image](https://user-images.githubusercontent.com/107726700/197845721-ea21214f-8f19-445e-b41b-09e9f301f415.png)

You may notice I filled one extra row when filling the DMX address column. This is because this extra value is the next starting position.

I'll do the same steps for the par lights. These are 5 channel fixtures, so now we do 131 + 5 = **136**, again filling one extra in the address column.

![image](https://user-images.githubusercontent.com/107726700/197846648-4acf09ef-8707-4cf0-89ec-aa7bbbed7a43.png)
![image](https://user-images.githubusercontent.com/107726700/197846659-f5678406-a2c4-47b5-bc85-ce1f8c313ed3.png)
![image](https://user-images.githubusercontent.com/107726700/197846664-51259f98-c850-40b4-a9b6-c98e5c705035.png)

Finally, the lasers. Back to 13 channels, 211 + 13 = **224**.

![image](https://user-images.githubusercontent.com/107726700/197851127-9bc94560-1e22-41b6-89ed-aca64088ae3b.png)
![image](https://user-images.githubusercontent.com/107726700/197851134-4283e4ed-5815-41ff-b20f-671024a14d46.png)

Now we've completed Universe 1. The process for more Universes is exactly the same, starting over at 1 each time.

When all of your Universes are complete, format to taste.

![image](https://user-images.githubusercontent.com/107726700/197850808-2dd29609-f46f-43b6-a62a-3d8ee2bb3fed.png)

You now have a patch sheet you can share with whoever you host, or make publicly available.
