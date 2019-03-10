Used manuals:
* https://cloud.google.com/python/setup
* https://cloud.google.com/vision/docs/quickstart-client-libraries

Action log:
1. Created project in cloud.google.com (bujo-poc)
2. Downloaded SDK from google cloud
3. Installed SDK (with Beta options)
4. Run Google Cloud SDK
5. Signed in (google redirects on page where you can choose an account and set permissions)
6. Selected project (bujo-poc)

![](https://github.com/kolhizin/bujo_poc/blob/master/forwiki/gcp_bujo_poc.png)

7. Ran `pip install --upgrade google-cloud-storage`
8. Ran `pip install --upgrade google-cloud-vision`

Note: At this point python code can complete all imports and at running fails with:
```
Could not automatically determine credentials.
Please set GOOGLE_APPLICATION_CREDENTIALS or explicitly create credentials and re-run the application.
For more information, please see https://cloud.google.com/docs/authentication/getting-started
```

9. Created service account and downloaded its private key

![](https://github.com/kolhizin/bujo_poc/blob/master/forwiki/gcp_service_account.png)

10. Saved private key at special location and set up environment variable *GOOGLE_APPLICATION_CREDENTIALS* pointing to this file.