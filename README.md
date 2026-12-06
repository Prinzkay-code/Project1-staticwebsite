# PROJECT 1               9th November 2026
## MY STATIC WEBSITE:AURORA PENDANT
1. Open AWS Console 
![Demo-image](images
2. Go to s3 buckets and create a new bucket
![Demo-image](
3. Put down the name of the bucket for example: Kay'spendant
![Demo-image](images
4. turn off the block all public access and aknowledge.
![Demo-image](images
5. Leave the rest of the settings the way it is and create bucket
![Demo-image](images
6. Go to the properties and scroll down to static website hosting
![Demo-image](images
7. Click edit and enable static website hosting
![Demo-image](images
8. Put the index and error documents. (Mostly index.html and error.html)Then save
![Demo-image](images
9. Go to permissions and go to bucket policy
![Demo-image](images
10. Click Edit and put this code below
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
        }
    ]
}
and then save
![Demo-image](images
11. Go to objects, click upload and add files and folders(index.html, java, images,etc) then click upload
![Demo-image](images
12. Test your website. Return to the Properties tab, scroll back down to Static website hosting, and copy the Bucket website endpoint URL.