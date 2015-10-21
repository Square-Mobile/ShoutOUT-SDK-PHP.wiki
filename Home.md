# ShoutOUT SDK PHP

## Introduction

This document provides required details to connect with ShoutOUT REST API for third parties.

Required PHP V5.0 or above. All the methods will return Response object which having properties, http status and the response data received from the API. You can use those details as described in the relevant method.

## Parameters

* Api Key

Unique id assigned to the account. *

* Access Key

Access key to access the API. *

* Secret Key

Secret key to access the API. *

* senderId

Sender Id assigned to your account. *

* MSISDN

Standard name for represent Mobile number.

**NOTE:** The parameters indicated with ‘*’ will be provided with your account.

## Methods

Initialize the ShoutOUT client as follow.

`require_once 'ShoutOUTClient.php';` //path to ShoutOUTClient.php

`$client = new \ShoutOUT\SDK\ShoutOUTClient(_access key_, _secret key_ ,_api key_);`

### Create a Contact

Create a contact under a group.

`require_once 'Model/Contact.php';`

init contact object

`$contact=new \ShoutOUT\SDK\Model\Contact(_msisdn_,_groupId_);`

You can add any other arbitrary attributes as follows.
 
`$contact->name='Michael';` 

Call add contact

`$response=$client->contactsPost($contact);` 

**Response:**
   
   201: success

       You will get the same response as payload as Json string.
			
       eg: {"group_ids":["413"],"msisdn":"94777123456","name":"Michael"}

   400: Parse error

       Can not parse the request. Check required parameters are present.

       eg: {"message":"Invalid mobile number","code":2}

   401: Authorization failed. Check your credentials.

   500: Internal error. Try again later.

       
### Send a Message

Send a message to given set of numbers. You can have up to 20 mobile numbers and minimum of 1 number in a single request. Mobile number should provide with the country code without ‘+’ sign and leading ‘0’ in the number. For an example, if number is 0778812345, then the format should be 94778812345.

Include message class

`require_once 'Model/Message.php';`

Init message model

`$message=new Model\Message(_senderId_,array(_msisdn1,msisdn2,..,msisdn20_),_message_);`

Send request

`$response=$client->messagesPost($message)`

**Response**

  201: Success
     
     You will receive the object with remaining balance and other details.

     eg: {"balance":47,"cost":1,"description":"Submit success","sent_on":"2015-10-20T11:43:39.278Z","status":"1001"}

   
   400: Bad Request

   401: Authorization Failed

   500: Internal Error 

      eg: {"message":"Internal error. Try again later!","code":"6"}
  