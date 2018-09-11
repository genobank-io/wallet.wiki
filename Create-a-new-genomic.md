**Create a new genomic:**

To do this you have to get to the Main page after generating or entering your keys and click "New Genomic"

![Main Page](https://s3-us-west-2.amazonaws.com/valerybriz123/images/main_page_wallet_new.png)

This will pop up a new screen with the option to upload a file or manually enter the information:

![New Genomic](https://s3-us-west-2.amazonaws.com/valerybriz123/images/new_genomic_page.png)

Here you can:

[Upload genomic files](https://github.com/genobank-io/wallet/wiki/Upload-a-genomic-file) or [manually enter the genomic information](https://github.com/genobank-io/wallet/wiki/Enter-the-genomic-information)

After you finish uploading the files and/or entering the information you have to provide the PIN to decrypt your Private key which will be used to encrypt the data and then click on "Submit".

![Pin and submit](https://s3-us-west-2.amazonaws.com/valerybriz123/images/pin_and_submit.png)

This will collect the files (if there's any) encrypt and upload them to S3, then a payload with the url of the files and the data (if there's any) will be created and sent to the rxchain, creating a new genomic object that you will be able to see in the main page.
