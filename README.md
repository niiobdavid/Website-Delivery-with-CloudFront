<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Website Delivery with CloudFront

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-cloudfront)

**Author:** Nii OB  
**Email:** niiobdavid@gmail.com

---

## Website Delivery with CloudFront

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-cloudfront_1dddddwe)

---

## Introducing Today's Project!

In this project, I will demonstrate how to use CloudFront to deliver websites globally. I'm doing this project to learn about CDNs (Content Delivery Networks) and to set up the presentation tier of a 3-tier architecture.

### Tools and concepts

Services I used were Amazon S3 and Amazon CloudFront. Key concepts I learnt include content delivery network (CDN), distributions, origin access control (OAC), performance load times, S3 static website hosting vs. CloudFront.

### Project reflection

This project took me approximately 40mins. The most challenging part was after the bucket policies and all permisions straightened out, I still couldn't load the website from CloudFront till I edited the distribution's general settings and put "index.html" in the "Default root object - optional" field. It was most rewarding to see both the Static website and CloudFront distributed site respond.

I chose to do this project today to learn about CloudFront and content delivery. This project met my goals and I successfully built the presentation of a 3-tier architecture. 

---

## Set Up S3 and Website Files

I started the project by creating an S3 bucket to store the website's files. I can't use CloudFront for this task because CloudFront is NOT a storage service. It is a delivery service for objects that are already stored elsewhere.

The three files that make up my website are index.html, which outlines the structure (texts and images)... style.css, which adds styling to 'html' elements... and script.js, which adds interactive elements like form submissions...

I validated that my website files work by opening index.html locally in my browser. I saw a simple webpage without errors, so the 3 files can be uploaded into S3.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-cloudfront_qgo7wcd3)

---

## Exploring Amazon CloudFront

Amazon CloudFront is a content delivery network, which means it caches web content (website files)  around the world. Businesses and developers use CloudFront because it speeds up their website perfomance.

To use Amazon CloudFront, I set up distributions, which are instructions that tell CloudFront how to deliver the content. I set up a distribution for my website and the origin is my S3 bucket.

My CloudFront distribution's default root object is index.html. This means that for users that visit my website's root URL, they will see the content described in index.html.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-cloudfront_qgo7wcdt)

---

## Handling Access Issues

When I tried visiting my distributed website, I ran into an access denied error because CloudFront doesn't have permission to access the S3 bucket yet.

My distribution's origin access settings were public, which means the bucket needs to be public too (which was not the case). This caused the access denied error because the objects in the bucket were not made public.

To resolve the error, I set up origin access control (OAC). OAC is a special user that's created to connect S3 with CloudFront (give CloudFront access) while still preventing public access to the bucket's objects. This improves bucket security.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-cloudfront_egrhntyu)

---

## Updating S3 Permissions

Once I set up my OAC, I still needed to update my bucket policy because its objects are still private to everyone, including CloudFront. Just creating  the OAC does not mean CloudFront automatically has access to S3.

Creating an OAC automatically gives me a policy I could copy, which grants my CloudFront distribution access to all the objects inside the S3 bucket.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-cloudfront_eg98ntyu)

---

## S3 vs CloudFront for Hosting

For my project extension, I'm comparing S3 with CloudFront. I initially had an error with static website hosting because the objects have not been made publicly available.

I tried resolving this by turning off "Block Public Access" in the S3 bucket. I still ran into an error (403 Forbidden) when accessing the static website url because the bucket policy still doesn't allow public access to the objects yet .

I could finally see my S3 hosted website when I updated my bucket policy to allow the public to access the bucket's objects. This worked because the bucket policy previously allowed only CloudFront access.

Compared to the permission settings for my CloudFront distribution, using S3 meant I had to enable public access to my bucket. I preferred using CloudFront because it meant bucket access is restricted to CloudFront only, which is great for security.

---

## S3 vs CloudFront Load Times

Load time means how long it takes for the browser to receive the requested content and display it for the user. The load times for the CloudFront site were faster than the S3 site because content is cached from edge locations.

A business would prefer CloudFront when performance /load times are important to them. S3 static website hosting might be sufficient when hosting a simple website without high performance/ load time requirements.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-cloudfront_12verpuh)

---

---
