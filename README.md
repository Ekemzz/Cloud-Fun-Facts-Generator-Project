# Cloud-Fun-Facts-Generator-Project
<img width="602" height="337" alt="image" src="https://github.com/user-attachments/assets/efb361b2-f158-4dbb-a147-b050358bea9e" />
<img width="634" height="343" alt="image" src="https://github.com/user-attachments/assets/44d8ebcb-be5f-4c89-b069-6a287cca4fd0" />


STEP 2.
Add code to code source and click on deploy to save code, and test it.

The source code for the lamda function is as follows; 
```
import random
import json

def lambda_handler(event, context):
    facts = [
        "AWS S3 was launched in 2006 and still rules cloud storage.",
        "Cloud computing can save companies up to 30% on IT costs.",
        "EC2 was one of the first AWS services to change IT forever.",
        "AWS offers more than 200 services — that’s more than Starbucks drinks!",
        "Cloud lets you pay-as-you-go, just like your Netflix subscription.",
        "The name 'Amazon Web Services' was first used back in 2002.",
        "AWS data centers are so secure they require palm scanners.",
        "Netflix runs most of its infrastructure on AWS.",
        "Amazon DynamoDB can handle more than 10 trillion requests per day.",
        "AWS Lambda was launched in 2014 and started the serverless trend.",
        "Cloud reduces CO₂ emissions by optimizing energy usage.",
        "AWS regions have multiple Availability Zones for reliability.",
        "Amazon originally created S3 to solve its own scaling issues.",
        "More than 80% of Fortune 500 companies use AWS.",
        "Cloud helps startups scale globally without huge upfront costs.",
        "Amazon’s first region outside the US was launched in Ireland (2007).",
        "AWS provides free tiers so students can build projects affordably.",
        "AWS CloudFront is one of the largest CDNs in the world.",
        "Serverless means you never patch servers — AWS does it for you!",
        "AWS is the market leader in cloud with ~32% share (as of 2025)."
    ]
    
    fact = random.choice(facts)
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"fact": fact})
    }

```
<img width="938" height="404" alt="image" src="https://github.com/user-attachments/assets/825107bd-b4c4-450e-84cf-a8680479bc6e" />


3. test the code. and save it.
<img width="754" height="408" alt="image" src="https://github.com/user-attachments/assets/601fc661-1219-441d-80b3-3309a9a09595" />


4. link this to an API
  <img width="674" height="364" alt="image" src="https://github.com/user-attachments/assets/693c49ac-b8ec-4514-90aa-3971018d084b" />
  <img width="953" height="380" alt="image" src="https://github.com/user-attachments/assets/44ae2770-e946-4dfd-8622-cf0b37605e51" />
  <img width="939" height="384" alt="image" src="https://github.com/user-attachments/assets/e748154d-63d4-4484-838c-2b2475df5e36" />
  <img width="933" height="368" alt="image" src="https://github.com/user-attachments/assets/195baa19-82d0-4c41-a7a4-f42991db4b4d" />
  <img width="946" height="395" alt="image" src="https://github.com/user-attachments/assets/5d2f2cfb-2c7b-4a4e-a70d-aa3cb3490264" />
  <img width="956" height="445" alt="image" src="https://github.com/user-attachments/assets/ed94ff1b-5b9b-417c-8e89-22734e3d5112" />
  <img width="959" height="389" alt="image" src="https://github.com/user-attachments/assets/075e0697-b23e-415b-852d-e5bee264f6ba" />

5. Lamda and dynamo db
   <img width="673" height="423" alt="image" src="https://github.com/user-attachments/assets/9c8c9917-713a-43b2-9c95-b9a0605a2458" />
   <img width="684" height="323" alt="image" src="https://github.com/user-attachments/assets/8e76f7d6-f22a-4e17-b7da-31ab36951dca" />
   <img width="675" height="388" alt="image" src="https://github.com/user-attachments/assets/5601e4a0-f386-49ae-9385-4dbb4f057f62" />

   ```
    { "FactID": "1", "FactText": "AWS S3 was one of the very first AWS services, launched in 2006." }
    { "FactID": "2", "FactText": "Netflix runs almost all of its infrastructure on AWS." }
    { "FactID": "3", "FactText": "Cloud computing can save companies up to 30% on IT costs." }
    { "FactID": "4", "FactText": "NASA uses AWS to store and share Mars mission data with the public." }
    { "FactID": "5", "FactText": "AWS has more than 200 fully featured services today." }
    { "FactID": "6", "FactText": "The 'cloud' doesn’t float in the sky, it’s made of giant data centers on Earth." }
    { "FactID": "7", "FactText": "More than 90% of Fortune 100 companies use AWS." }
    { "FactID": "8", "FactText": "AWS data centers are so secure that they require retina scans and 24/7 guards." }
    { "FactID": "9", "FactText": "Serverless doesn’t mean there are no servers, it just means you don’t manage them." }
    { "FactID": "10", "FactText": "Each AWS Availability Zone has at least one independent power source and cooling system." }
    { "FactID": "11", "FactText": "Amazon once accidentally took down parts of the internet when S3 had an outage in 2017." }
    { "FactID": "12", "FactText": "The fastest-growing AWS service is Amazon SageMaker, used for Machine Learning." }
    { "FactID": "13", "FactText": "The word 'cloud' became popular in the 1990s as a metaphor for the internet." }
    { "FactID": "14", "FactText": "AWS Lambda can automatically scale from zero to thousands of requests per second." }
    { "FactID": "15", "FactText": "More data is stored in the cloud today than in all personal computers combined." }

   ```
   <img width="644" height="380" alt="image" src="https://github.com/user-attachments/assets/e18c9439-be89-4844-a7de-a355f2bb13fe" />
   <img width="677" height="373" alt="image" src="https://github.com/user-attachments/assets/19090dc1-e936-4e7f-b358-3c76b007b15b" />
   <img width="668" height="359" alt="image" src="https://github.com/user-attachments/assets/e29619bd-a254-4610-b9e1-d6beee14b0da" />
   <img width="665" height="356" alt="image" src="https://github.com/user-attachments/assets/74765bf3-a08e-4843-8310-f79b37638c17" />

   ```
   import boto3
   import random
   import json
    
   # Create DynamoDB client
   dynamodb = boto3.resource("dynamodb")
   table = dynamodb.Table("CloudFacts")

   def lambda_handler(event, context):
       # Scan entire table (not efficient for huge tables, but fine here)
       response = table.scan()
       items = response.get("Items", [])

       if not items:
           return {
              "statusCode": 500,
              "body": json.dumps({"error": "No facts found"})
          }

       # Pick random fact
       fact = random.choice(items)["FactText"]
    
        return {
            "statusCode": 200,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps({"fact": fact})
        }
   ```
   <img width="638" height="370" alt="image" src="https://github.com/user-attachments/assets/6c7f2393-c50c-40cd-aa2e-de7943379625" />
6. Use aws amplify for frontend
   <img width="668" height="341" alt="image" src="https://github.com/user-attachments/assets/45df9af8-b0a4-406c-adca-b4d7afbe2d08" />

```
   <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cloud Fun Facts Generator</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .container {
      background: white;
      border-radius: 20px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
      padding: 40px;
      max-width: 600px;
      width: 100%;
      text-align: center;
    }

    .title {
      font-size: 2.5rem;
      color: #2d3748;
      margin-bottom: 10px;
      background: linear-gradient(135deg, #667eea, #764ba2);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .subtitle {
      font-size: 1.1rem;
      color: #718096;
      margin-bottom: 30px;
    }

    .fact-box {
      background: #f7fafc;
      border-radius: 15px;
      padding: 30px;
      margin: 30px 0;
      min-height: 120px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .fact-text {
      font-size: 1.2rem;
      line-height: 1.6;
      color: #2d3748;
    }

    .loading {
      color: #667eea;
      font-style: italic;
    }

    .generate-btn {
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      color: white;
      border: none;
      padding: 15px 30px;
      font-size: 1.1rem;
      font-weight: 600;
      border-radius: 50px;
      cursor: pointer;
      transition: transform 0.2s ease;
      box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
    }

    .generate-btn:hover {
      transform: translateY(-2px);
    }

    .generate-btn:disabled {
      opacity: 0.7;
      cursor: not-allowed;
      transform: none;
    }

    .tech-info {
      margin-top: 30px;
      padding-top: 20px;
      border-top: 1px solid #e2e8f0;
      font-size: 0.9rem;
      color: #718096;
    }

    .error {
      background: #fed7d7;
      color: #c53030;
      padding: 15px;
      border-radius: 10px;
      margin: 20px 0;
    }

    @media (max-width: 640px) {
      .container {
        padding: 30px 20px;
      }

      .title {
        font-size: 2rem;
      }

      .fact-text {
        font-size: 1.1rem;
      }
    }
  </style>
</head>

<body>
  <div class="container">
    <h1 class="title">☁️ Cloud Fun Facts</h1>
    <p class="subtitle">Discover amazing facts about cloud computing!</p>

    <div class="fact-box">
      <p class="fact-text" id="factText">
        Click the button below to get a fun cloud fact!
      </p>
    </div>

    <button class="generate-btn" id="generateBtn" onclick="getFact()">
      Generate Fun Fact
    </button>

    <div class="tech-info">
      Powered by AWS Lambda + API Gateway + DynamoDB + Bedrock AI
    </div>
  </div>

  <script>
    // 👇 REPLACE THIS WITH YOUR ACTUAL API ENDPOINT
    const API_URL = "https://YOUR-API-ID.execute-api.us-east-1.amazonaws.com/funfact";

    async function getFact() {
      const btn = document.getElementById("generateBtn");
      const factText = document.getElementById("factText");

      // Show loading
      btn.disabled = true;
      btn.textContent = "Loading...";
      factText.textContent = "Getting your fact...";
      factText.className = "fact-text loading";

      try {
        const response = await fetch(API_URL);
        const data = await response.json();

        factText.textContent = data.fact;
        factText.className = "fact-text";
      } catch (error) {
        factText.innerHTML =
          '<div class="error">Could not fetch fact. Check your API endpoint!</div>';
        console.error("Error:", error);
      }

      // Reset button
      btn.disabled = false;
      btn.textContent = "Generate Another Fact";
    }

    // Check if API is configured
    window.onload = function () {
      if (API_URL.includes("YOUR-API-ID")) {
        document.getElementById("factText").innerHTML =
          '<div class="error">Please update API_URL in the script with your actual API Gateway endpoint</div>';
      }
    };
  </script>
</body>
</html>

```
<img width="681" height="378" alt="image" src="https://github.com/user-attachments/assets/1ebbadf0-fc25-4f96-9721-6d9d030ab9e2" />
<img width="662" height="353" alt="image" src="https://github.com/user-attachments/assets/b4106640-fe59-41fd-9302-c43d5e4465ca" />
<img width="689" height="387" alt="image" src="https://github.com/user-attachments/assets/e7cc065f-5278-4729-91be-42644227ff76" />
<img width="640" height="350" alt="image" src="https://github.com/user-attachments/assets/c852feb2-e815-4a8d-8def-c2248a4472b4" />
<img width="665" height="379" alt="image" src="https://github.com/user-attachments/assets/4ca8d6e6-29d8-44c6-87c1-1ee831bea744" />
<img width="694" height="396" alt="image" src="https://github.com/user-attachments/assets/23c602ab-2947-4a5b-80eb-72d97082a5ca" />
<img width="634" height="381" alt="image" src="https://github.com/user-attachments/assets/f347ea87-2dd2-4d25-900a-bb4a1c787a9b" />














