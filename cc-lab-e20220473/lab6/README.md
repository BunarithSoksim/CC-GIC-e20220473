# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** Bunarith Soksim
- **Student ID:** e20220473
- **Learner Lab user name:** voclabs/user4518487=Soksim
- **Bucket name:** my-bucket-920454954392
- **Date completed:** December 10, 2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

I uploaded two files, one at a time: `image4.png` and `KhmerMart_Pipeline.pdf`. The function created two folders, `png/` and `pdf/`, and moved each file into the folder for its type. The screenshot shows `image4.png` inside `png/`.

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

After the first upload, the function logged `We have 1 png file(s).` The log stream also shows the Lambda INIT_START, START, END and REPORT lines with their timestamps.

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. **What happens from Upload until the log line appears?**
   1. I upload a file in the **Amazon S3** console, which stores it in the bucket as a PUT.
   2. S3 sees the PUT event and, through the bucket's event notification (the trigger), invokes the Lambda function. Lambda added the permission for S3 to do this when I created the trigger.
   3. **AWS Lambda** starts the function. It uses **IAM** (`LabRole`) as its execution role to get permissions.
   4. The code reads the bucket name and object key from the event. It finds the file extension, copies the object into a folder named after that extension (for example `png/`), and deletes the original, because S3 has no move.
   5. The function lists the objects in the bucket, counts the files in each folder, and prints `We have N type file(s).`
   6. Lambda sends everything the function prints to **Amazon CloudWatch Logs**, into the log group `/aws/lambda/educative-lambda-function`. I opened the newest log stream and saw the line there.

2. **Why only PUT?** The function writes into the same bucket that triggers it. An upload is a PUT event, but the function's `copy_object` call is a Copy event. Because the trigger listens only to PUT, the function's own copy does not start the function again. With **All object create events**, every copy would start the function again. With this code, the second run would try to copy `png/image4.png` onto itself, and S3 refuses that, so the run would fail and Lambda would retry it. With code that writes a new key each time, it would become an endless loop that increases Lambda usage and cost.

3. **Which two permissions does `LabRole` need?**
   - **S3 access to the bucket:** reading, copying, deleting and listing objects (for example `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, `s3:ListBucket`).
   - **CloudWatch Logs access:** creating the log group and log stream and writing log events (`logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`).

4. **Who runs the code, and what do I pay for?** AWS runs the code. Lambda is serverless, so I never created, started or stopped a server, and AWS manages the servers, operating system and scaling. I pay only for what the function uses: the number of requests and the compute time (duration × memory). In my run, the REPORT line showed a billed duration of 1150 ms at 128 MB of memory. S3 storage and CloudWatch log storage also cost a small amount.

## Problems and how I solved them

- The new Lambda console put the **Architecture** and **Execution role** settings under **Additional settings**, and the **ARM64 architecture** toggle was on by default. I turned it off to use x86_64 as the lab requires, and I set the existing role to `LabRole`.
- My first S3 screenshot showed the bucket root with a "Loading objects is delayed" banner. I opened the `png/` folder, waited for the file to appear, and took the screenshot again.

## AI note

An AI tool pointed out that the ARM64 toggle was on in my Lambda form while the lab requires x86_64. I checked this by looking at the form in the console and turned the toggle off before creating the function.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.