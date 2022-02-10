# Vision / AI / ML 

## The AutoML Video Intelligence Classification workflow
AutoML Video Intelligence Classification uses a standard machine learning workflow:

1. Gather your data: Determine the data you need for training and testing your model based on the outcome you want to achieve.
2. Prepare your data: Make sure your data is properly formatted and labeled.
3. Train: Set parameters and build your model.
4. Evaluate: Review model metrics.
5. Deploy and predict: Make your model available to use.

## Goals

### Teach computer what 'chase' video looks like

https://cloud.google.com/video-intelligence/automl/docs/quickstart-console

Using google cloud autoML video and youtube-dl we can download a bunch
of chase videos, upload them to google storage (gs), label multiple segments
in each file in a CSV, and then process them in the cloud.

* Preparing the CSV

https://cloud.google.com/video-intelligence/automl/docs/prepare#csv

