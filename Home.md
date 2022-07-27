# Welcome to the Lambda_functions wiki!

**Deleting objects from the s3**

## Deleting objects from a folder inside the bucket

* It will not work if you create the file through AWS CLI along with the folder path that is not present in the s3 bucket 
ex: `aws s3 cp <file-to-copy> s3://alok-test-bkt/folder1/subfolder1/subfolder2/` _(and the folder name i.e. prefix set as folder1 in your lambda function)_ as there is no folder `folder1/subfolder1/subfolder2/` in s3 so this cmd will create the respective folder and copy the file in that.
* But This lambda function will delte everything `folder1/subfolder1/subfolder2/file.txt` because [ S3 stores "objects"](https://stackoverflow.com/questions/6791257/add-folder-in-amazon-s3-bucket#:~:text=There%20are%20no%20folders%20in,GUI%20tool%20and%20AWS%20Console.) and this `folder1/subfolder1/subfolder2/file.txt` s3 will take it as a single object(file) and therefor it will delete the whole.

* So for this to work, create a folder (and mention that in prefix of the below code) from the console. so evey object in that folder will delete once this function trigers. 

refer: 


```
from mailbox import Error
from socket import error
import boto3
import time, urllib
import json
import datetime  
import os
import pathlib
import sys

s3 = boto3.client('s3')


def lambda_handler(event, context):
    bucket = os.environ["bucket"]                                               #bucket name
    prefix = os.environ["prefix"]                                               #prefix = foldername
    deletetimeinseconds = int(os.environ["deletetimeinseconds"])

    try:
        listdata = s3.list_objects_v2(Bucket=bucket, Prefix=prefix)
        contents = listdata['Contents'] if "Contents" in listdata else []
        print(contents)
        for item in contents:
            file_name = item['Key'] if 'Key' in item else None
            if not file_name:
                print(f'It seems to be a folder, skipping it: {file_name}')
                continue
            if file_name.endswith((".pdf", ".json", ".txt", ".xml", ".")):        #file type to be deleted 
                print(f'File is pdf: {file_name}')
                lastmodified = str(item['LastModified'])
                print (f'File: {file_name}, lastmodified: {lastmodified}')
                time_split=lastmodified.split(' ')
                a=time_split[0].split('-')
                b=time_split[1].split(':')
                y=int(a[0])
                m=int(a[1])
                d=int(a[2])
                h=int(b[0])
                n=int(b[1])
                print("l_modified_time:", y, m, d, h, n)
                l_epoch_time = datetime.datetime(y, m, d, h, n).timestamp()
                t_epoch = time.time()
                actualtime = int(t_epoch) - int(l_epoch_time)
                print (f'File: {file_name}, actualtime: {actualtime}')
                if actualtime > deletetimeinseconds:
                    print (f'Deleting File: {file_name}, as the time exceeded, actualtime: {actualtime}, deletetimeinseconds: {deletetimeinseconds}')
                    s3.delete_object(Bucket=bucket, Key=file_name)
                else:
                     print (f'Skipping deletion of file: {file_name}, as the time did not exceeded, actualtime: {actualtime}, deletetimeinseconds: {deletetimeinseconds}')
            else:
                print(f'File is not a pdf: {file_name}')
            
    except Exception as e:
        print(f'Found exception: {str(e)}')
```




## Deleting objects from a bucket 

* This below code will delete everything in a bucket.
* Works in bucket level. 


`
import boto3
import time, urllib
import json
import datetime  
import os

s3 = boto3.client('s3')

def lambda_handler(event, context):
    bucket = "alok-test-bkt"                              #s3 bucket name
    try:
        listdata = s3.list_objects_v2(Bucket=bucket)      #listing obects from bucket
        contents = listdata['Contents'] if "Contents" in listdata else []
        for key in contents:
          lastmodified = str(key['LastModified'])         #storing last modified time of object
          print ("lastmodified:", lastmodified)
          #converting lastmodified time to epoch time
          time_split=lastmodified.split(' ')
          a=time_split[0].split('-')
          b=time_split[1].split(':')
          y=int(a[0])
          m=int(a[1])
          d=int(a[2])
          h=int(b[0])
          n=int(b[1])
          
          print("l_modified_time", y, m, d, h, n)           #year, month, day, hour, min
          # using the timestamp() function to convert datetime into epoch time  
          l_epoch_time = datetime.datetime(y, m, d, h, n).timestamp()  
          # printing the values  
          print("Converted epoch time of objects:", l_epoch_time)  
        
          t_epoch = time.time()                             #current time 
          print(f"The epoch time is now: {t_epoch}")
          actualtime = int(t_epoch) - int(l_epoch_time)     #time since object created
          print("actualtime:",actualtime)
          
          deletetime=int(os.environ['deletetime'])          #key:deletetime, value:30(environment variable. can give direct value)
          print(type(deletetime))                           #delete time is in sec.(e.g. deletetime=30)
          
          if actualtime > deletetime:
            s3.delete_object(Bucket=bucket, Key=key["Key"])
            print(f'{key["Key"]}')
            print('Object Deleted!!!')
          else:
            print("Oops, check your code!!!!!!!")
          
    except Exception as err:
        print ("Error -"+str(err))
        return err
`