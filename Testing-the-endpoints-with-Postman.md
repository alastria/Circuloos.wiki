We have attached a postman collection in this repository to showcase how to perform the calls to an AWS App Runner instance that is running this service.  

## Requirements
You can get postman from [their official website.](https://www.postman.com/)  

## Importing the collection
With postman, you can then import the `circuloos.postmanCollection.json` in this repository.  

You will either want to download the file by clicking the download button:  
![image](https://github.com/alastria/Circuloos/assets/17557714/494858c8-5633-45db-bf9b-4339934dd44f)

Or you can get a URL directly to the file on GitHub by clicking on the `raw` button when viewing the file:  
![image](https://github.com/alastria/Circuloos/assets/17557714/79a19011-9dc5-4ae3-981c-57f20468161b)

To import the file so, you will want to open postman, then on the top left click on `File` then click on `Import...`, or alternatively use the `Ctrl+O` default key bind to import:  
![image](https://github.com/alastria/Circuloos/assets/17557714/774ffb7c-cb21-4c13-8932-25b8f2f0d083)

You can then select the file you downloaded, or paste the URL of the raw file on GitHub (example URL: `https://raw.githubusercontent.com/alastria/Circuloos/main/circuloos.postmanCollection.json?token=GHSAT0AAAAAACSCHFJ2ITWIEZS2T4O5PXFWZSW65NA`):  
![image](https://github.com/alastria/Circuloos/assets/17557714/7e5e7240-8947-4a5b-acaf-861781fef4ac)

Postman will then automatically import the collection, and it will now be usable by you to test:  
![image](https://github.com/alastria/Circuloos/assets/17557714/eacaa0f0-a4b1-4d35-b473-7d0462e1bd3a)

## Setting up the collection
Before you are able to execute any tests, you will have to get an API Key from us.  
If you already have an API Key, then in postman, within the collection itself, you should navigate to the variables tab:  
![image](https://github.com/alastria/Circuloos/assets/17557714/afed22d7-8494-4e30-9827-ffe732cff53e)

You will see 2 variables, the `host` (to what server postman will send the requests to) and the `api-key` (to authenticate to the instance we deployed in AWS App Runner).  
You will want to paste your API Key directly into the current value of the `api-key` variable like so:  
![image](https://github.com/alastria/Circuloos/assets/17557714/5e8c57b3-7cd3-460d-940a-29d89901eba6)

Dont forget to save the change you just made either with `Ctrl+S` or by pressing the `Save` button!  
Once you have done this, the collection is set up, and you can start running the tests.

## Tests
There are a total of 4 requests prepared in this postman collection, 2 for each Smart Contract that is deployed with this application.  

The first Smart Contract is the Single Storage, which stores a single value of the type `String`, or in other words: any character or sequence of characters that you can typically type on your keyboard can be stored within it.

The second Smart Contract is the Struct Storage, which stores an object defined in the contract. This object can have many individual values, but for the purposes of this example, it only stores 2:  
- `storedHash`, which is a `String`, and like before, can store any character or sequence of characters that you can typically type on your keyboard
- `number`, which is an unsigned 256-bit integer (a number that can store the values from 0 to (2^256)-1 [also known as the very long number: 115,792,089,237,316,195,423,570,985,008,687,907,853,269,984,665,640,564,039,457,584,007,913,129,639,935] )

### Test group 1: Single data type storage

There are 2 tests for single data type storage, a `GET` request named `Single Storage - Retrieve Value` which will read the single value the smart contract is storing and return it to you, and a `POST` request named `Single Storage - Store Value` which will write the single value in the body of the request to the smart contract.

The first test you should run is the `GET` request named `Single Storage - Retrieve Value`.  
This should return you an initial value that is stored, or an empty response if there is nothing currently stored.  

To run it, you will first have to open the request by clicking on it:  
![image](https://github.com/alastria/Circuloos/assets/17557714/2b48047d-ebd2-4f40-a761-98a078c844d9)

Once you have it open, simply clicking on `Send` should run the test:  
![image](https://github.com/alastria/Circuloos/assets/17557714/32db29b3-882f-4115-919b-69931d9d159a)

If all went well, you should be able to see a result on the bottom of your screen.  
This result details if everything went well, as well as the response from the service:
![image](https://github.com/alastria/Circuloos/assets/17557714/60decbd0-4f8c-4f0c-958a-fbc02c0819e9)

You can see in the image that there is a `Status: 200 OK` on the response.  
If you have it saying `Status: 403 Forbidden`, go back to [Setting up the collection](https://github.com/alastria/Circuloos/wiki/Testing-the-endpoints-with-Postman#setting-up-the-collection) and make sure the API key is correct, with no additional spaces or characters, and that you saved the collection.
Example of it saying `Status: 403 Forbidden`:  
![image](https://github.com/alastria/Circuloos/assets/17557714/e7c6d8f4-e1ab-4a8e-bb0b-653d7a01a33e)


Once you have ran the first test, you can then run the second test, which is the `POST` request named `Single Storage - Store Value`.  
With this test, you can change the stored value that the first test returned for you.

To run it, you will first have to open the request by clicking on it:  
![image](https://github.com/alastria/Circuloos/assets/17557714/20970af1-82de-4e9e-af15-3d94d0064d75)

Once you have it open, navigate to the `Body` tab within the request.  
You will be able to see an example as to how you can update the value within the Smart Contract:  
![image](https://github.com/alastria/Circuloos/assets/17557714/cba9ea19-18dc-4542-b09e-8d48d5a2d89c)

Feel free to change the value in between the double quotes (`"`) to something else.  
Once you are ready, you can run the request by pressing the `Send` button:  
![image](https://github.com/alastria/Circuloos/assets/17557714/c7a0918a-3fef-4a47-9404-30e5cf9dc684)

If all went well, you should be able to see a new result on the bottom of your screen.  
This result provides you with the transaction receipt from the blockchain after executing the smart contract:  
![image](https://github.com/alastria/Circuloos/assets/17557714/ebc944f1-c68e-4bf1-b228-03cabc502b0a)

You can see in the image that there is a `Status: 200 OK` on the response.  
If you have it saying `Status: 403 Forbidden`, go back to [Setting up the collection](https://github.com/alastria/Circuloos/wiki/Testing-the-endpoints-with-Postman#setting-up-the-collection) and make sure the API key is correct, with no additional spaces or characters, and that you saved the collection.
Example of it saying `Status: 403 Forbidden`:  
![image](https://github.com/alastria/Circuloos/assets/17557714/e7c6d8f4-e1ab-4a8e-bb0b-653d7a01a33e)

And that is it for the Single Storage tests, you can re-run the `GET` request if you wish in order to see the updated value.

### Test group 2: Struct data type storage

There are 2 tests for the Struct data type storage, a `GET` request named `Struct Storage - Retrieve Value` which will read the Struct value the smart contract is storing and return it to you, and a `POST` request named `Struct Storage - Store Value` which will write the Struct value in the body of the request to the smart contract.

The first test you should run is the `GET` request named `Struct Storage - Retrieve Value`.  
This should return you an initial value that is stored at all times, in the form of a JSON Object.

To run it, you will first have to open the request by clicking on it:  
![image](https://github.com/alastria/Circuloos/assets/17557714/8f60b358-a339-475a-a971-4e750e54b21d)

Once you have it open, simply clicking on `Send` should run the test:  
![image](https://github.com/alastria/Circuloos/assets/17557714/b013d7ce-2d93-47d4-963a-dd0e513d4878)

If all went well, you should be able to see a result on the bottom of your screen.  
This result details if everything went well, as well as the response from the service:
![image](https://github.com/alastria/Circuloos/assets/17557714/ec73f20c-ef28-4faa-b238-e0173eade688)

As you can see, the result differs from the Single Storage, as we get a JSON Object rather than just one value

You can see in the image that there is a `Status: 200 OK` on the response.  
If you have it saying `Status: 403 Forbidden`, go back to [Setting up the collection](https://github.com/alastria/Circuloos/wiki/Testing-the-endpoints-with-Postman#setting-up-the-collection) and make sure the API key is correct, with no additional spaces or characters, and that you saved the collection.
Example of it saying `Status: 403 Forbidden`:  
![image](https://github.com/alastria/Circuloos/assets/17557714/e7c6d8f4-e1ab-4a8e-bb0b-653d7a01a33e)


Once you have ran the first test, you can then run the second test, which is the `POST` request named `Struct Storage - Store Value`.  
With this test, you can change the stored value that the first test returned for you.

To run it, you will first have to open the request by clicking on it:  
![image](https://github.com/alastria/Circuloos/assets/17557714/d59ab12d-0cea-4235-b195-7aa6f3711fe2)

Once you have it open, navigate to the `Body` tab within the request.  
You will be able to see an example as to how you can update both values within the Smart Contract:  
![image](https://github.com/alastria/Circuloos/assets/17557714/a30eda6d-3f31-4b54-843e-46e0ff3b4016)

Feel free to change either or both values in between the double quotes (`"`) to something else.  
Once you are ready, you can run the request by pressing the `Send` button:  
![image](https://github.com/alastria/Circuloos/assets/17557714/b4975a90-ee89-42e9-bb67-689a83468dda)

If all went well, you should be able to see a new result on the bottom of your screen.  
This result provides you with the transaction receipt from the blockchain after executing the smart contract:  
![image](https://github.com/alastria/Circuloos/assets/17557714/f195c429-0a3b-40b7-9baa-e013bce5c382)

You can see in the image that there is a `Status: 200 OK` on the response.  
If you have it saying `Status: 403 Forbidden`, go back to [Setting up the collection](https://github.com/alastria/Circuloos/wiki/Testing-the-endpoints-with-Postman#setting-up-the-collection) and make sure the API key is correct, with no additional spaces or characters, and that you saved the collection.
Example of it saying `Status: 403 Forbidden`:  
![image](https://github.com/alastria/Circuloos/assets/17557714/e7c6d8f4-e1ab-4a8e-bb0b-653d7a01a33e)

And that is it for the Struct Storage tests, you can re-run the `GET` request if you wish in order to see the updated value.