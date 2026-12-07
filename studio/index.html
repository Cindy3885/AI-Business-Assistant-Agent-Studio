
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Business Assistant Studio</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:28px 16px;font-family:Arial,sans-serif;background:#101827;color:#f1f5f9}
.container{max-width:1000px;margin:auto}
header{margin-bottom:26px}
header h1{font-size:30px;margin-bottom:8px}
header p,.small{color:#aab7ca;line-height:1.6}
.panel{background:#1c293b;border:1px solid #34445c;border-radius:12px;padding:24px;margin-bottom:20px}
.panel h2{margin-top:0;font-size:20px}
label{display:block;margin:18px 0 8px;font-weight:bold}
select,textarea{width:100%;padding:13px;border-radius:7px;border:1px solid #53647d;background:#101827;color:white;font-size:15px}
textarea{min-height:145px;resize:vertical;line-height:1.5}
button{padding:12px 18px;border:0;border-radius:7px;cursor:pointer;font-size:14px;font-weight:bold;margin:12px 8px 0 0}
button:disabled{opacity:.45;cursor:not-allowed}
.primary{background:#6875ed;color:white}
.secondary{background:#34445c;color:white}
button:hover{opacity:.88}
.status{margin-top:15px;padding:12px;border-radius:7px;background:#26374d;color:#dbeafe;line-height:1.5;white-space:pre-wrap;overflow-wrap:anywhere}
.output{margin-top:22px}
.output textarea{min-height:280px}
.links{display:flex;flex-wrap:wrap;gap:18px;margin-top:18px}
.links a{color:#aab7ff;text-decoration:none}
.links a:hover{text-decoration:underline}
footer{text-align:center;color:#8493a9;font-size:13px;padding:25px 0}
</style>
</head>
<body>
<div class="container">

<header>
<h1>AI Business Assistant Studio</h1>
<p>Your workspace for practical AI-powered business assistants. Select an assistant, describe your business request and receive an AI-generated response.</p>
</header>

<div class="panel">
<h2>Choose Your Assistant</h2>
<label for="assistantSelect">Select an assistant</label>
<select id="assistantSelect">
<option value="">Loading assistants...</option>
</select>

<div class="links">
<a id="readmeLink" href="#" target="_blank" rel="noopener" hidden>Assistant README</a>
<a id="testLink" href="#" target="_blank" rel="noopener" hidden>Test Cases</a>
</div>

<div id="status" class="status">Connecting to the assistant library...</div>
</div>

<div class="panel">
<h2>Business Request</h2>
<label for="userRequest">What would you like the assistant to help with?</label>
<textarea id="userRequest" maxlength="1500" placeholder="Describe your business task, question or problem here..."></textarea>
<p class="small">Use fictional business information for testing. Do not enter confidential customer or company data.</p>

<button class="primary" id="generateButton" disabled>Generate AI Response</button>

<div class="output" id="outputSection" hidden>
<label for="responseOutput">AI Assistant Response</label>
<textarea id="responseOutput" readonly placeholder="Your AI-generated response will appear here."></textarea>
<button class="secondary" id="copyButton">Copy Response</button>
</div>
</div>

<div class="panel">
<h2>About the Studio</h2>
<p class="small">Ten specialised business assistants designed to support business operations, customer service, communication, problem-solving, sales enquiries and business knowledge management.</p>
</div>

<footer>Created by Cindy Swigelaar</footer>
</div>

<script>
const REPO = "Cindy3885/AI-Business-Assistant-Agent-Studio";
const BRANCH = "main";

/* Confirmed Version 3 Apps Script deployment */
const BACKEND_URL = "https://script.google.com/macros/s/AKfycby8h64udnWfVK_FtBeP-xPgm3f8jmlcC6fmAaTEVpM5sCiKwcLlIiX2u_BisKnSJMr0/exec";

/* Allow up to 210 seconds for the backend response */
const BACKEND_TIMEOUT = 210000;

const API_BASE = "https://api.github.com/repos/" + REPO;

const assistants = [
{name:"Business Operations Assistant",match:"businessoperations"},
{name:"Customer Service Response Assistant",match:"customerserviceresponse"},
{name:"Customer Complaint Categorisation Assistant",match:"customercomplaintcategorisation"},
{name:"Email & Document Drafting Assistant",match:"emaildocumentdrafting"},
{name:"Supplier Communication Assistant",match:"suppliercommunication"},
{name:"Meeting & Task Summary Assistant",match:"meetingtasksummary"},
{name:"Business Problem Identification Assistant",match:"businessproblemidentification"},
{name:"Business Procedure & Policy Assistant",match:"businessprocedurepolicy"},
{name:"Sales Enquiry Qualification Assistant",match:"salesenquiryqualification"},
{name:"Business Information & Knowledge Assistant",match:"businessinformationknowledge"}
];

let assistantFolders = [];
let repositoryFiles = [];
let selectedFolder = null;

const select = document.getElementById("assistantSelect");
const statusBox = document.getElementById("status");
const requestBox = document.getElementById("userRequest");
const generateButton = document.getElementById("generateButton");
const outputSection = document.getElementById("outputSection");
const responseOutput = document.getElementById("responseOutput");

function normalise(value){
return value.toLowerCase().replace(/[^a-z0-9]/g,"");
}

function setStatus(message){
statusBox.textContent = message;
}

function findAssistantFolder(match){
return assistantFolders.find(folder=>{
const name = normalise(folder.name);
return name === match || name.startsWith(match);
}) || null;
}

/*
Find documentation in:
1. The prompt folder itself.
2. Its matching assistant parent folder.
3. A matching assistant folder above an intermediate
   "assistants" directory.

This handles the different folder structures in this repository.
*/
function findRelatedFile(promptFolderPath,match,fileNames){

let currentPath = promptFolderPath;

while(currentPath){

const found = repositoryFiles.find(path=>{
const slash = path.lastIndexOf("/");
const parent = path.substring(0,slash);
const filename = path.substring(slash + 1).toLowerCase();

return parent === currentPath &&
fileNames.includes(filename);
});

if(found) return found;

const lastSlash = currentPath.lastIndexOf("/");

if(lastSlash === -1) break;

const parentPath = currentPath.substring(0,lastSlash);
const parentName = parentPath.substring(parentPath.lastIndexOf("/") + 1);
const normalisedParent = normalise(parentName);

/* Allow a matching assistant parent folder */
if(normalisedParent === match || normalisedParent.startsWith(match)){
currentPath = parentPath;
continue;
}

/*
Allow one intermediate "assistants" folder only when
the folder above it belongs to the selected assistant.
*/
if(normalisedParent === "assistants"){

const grandParentPath = parentPath.substring(0,parentPath.lastIndexOf("/"));

if(!grandParentPath) break;

const grandParentName = grandParentPath.substring(grandParentPath.lastIndexOf("/") + 1);
const normalisedGrandParent = normalise(grandParentName);

if(normalisedGrandParent !== match &&
!normalisedGrandParent.startsWith(match)){
break;
}

currentPath = parentPath;
continue;
}

break;
}

return null;
}

function githubFileUrl(path){
return "https://github.com/" + REPO + "/blob/" + BRANCH + "/" +
path.split("/").map(encodeURIComponent).join("/");
}

async function initialiseStudio(){

try{

setStatus("Searching GitHub for the ten assistant prompt files...");

const response = await fetch(API_BASE + "/git/trees/" + BRANCH + "?recursive=1");

if(!response.ok){
throw new Error("GitHub directory request failed. HTTP " + response.status);
}

const data = await response.json();

if(data.truncated){
throw new Error("GitHub returned an incomplete assistant directory.");
}

repositoryFiles = (data.tree || [])
.filter(item=>item.type === "blob")
.map(item=>item.path);

assistantFolders = [];

repositoryFiles.forEach(path=>{

if(path.toLowerCase().endsWith("/prompt.md")){

const folderPath = path.substring(0,path.lastIndexOf("/"));

assistantFolders.push({
name:folderPath.split("/").pop(),
path:folderPath,
promptPath:path
});

}

});

select.innerHTML = '<option value="">Choose your assistant</option>';

let foundCount = 0;

assistants.forEach((assistant,index)=>{

const folder = findAssistantFolder(assistant.match);
const option = document.createElement("option");

option.value = String(index);
option.textContent = assistant.name;

if(!folder){

option.disabled = true;
option.textContent += " (Prompt not found)";

}else{

foundCount++;

}

select.appendChild(option);

});

setStatus(foundCount + " of 10 assistant prompt files found in GitHub.");

if(foundCount === 0){
throw new Error("No matching assistant prompt files were found. Check the repository folder names.");
}

}catch(error){

select.innerHTML = '<option value="">Assistant library unavailable</option>';
setStatus("GitHub connection error: " + error.message);

}

}

function updateSelection(){

const index = select.value;

selectedFolder = null;
generateButton.disabled = true;
outputSection.hidden = true;
responseOutput.value = "";

const readmeLink = document.getElementById("readmeLink");
const testLink = document.getElementById("testLink");

readmeLink.hidden = true;
testLink.hidden = true;

if(index === ""){

setStatus("Please choose an assistant.");
return;

}

const assistant = assistants[Number(index)];

selectedFolder = findAssistantFolder(assistant.match);

if(!selectedFolder){

setStatus("The selected assistant prompt could not be found.");
return;

}

/* Find documentation in the correct assistant folder structure */
const readmePath = findRelatedFile(
selectedFolder.path,
assistant.match,
["readme.md"]
);

const testPath = findRelatedFile(
selectedFolder.path,
assistant.match,
["test-cases.md","test_cases.md","testcases.md"]
);

if(readmePath){

readmeLink.href = githubFileUrl(readmePath);
readmeLink.hidden = false;

}

if(testPath){

testLink.href = githubFileUrl(testPath);
testLink.hidden = false;

}

generateButton.disabled = false;

let message = assistant.name + " selected. Prompt found: " + selectedFolder.promptPath;

if(!readmePath){
message += "\nREADME file not found in this assistant folder or its matching parent folder.";
}

if(!testPath){
message += "\nTest cases file not found in this assistant folder or its matching parent folder.";
}

setStatus(message);

}

function callBackend(promptPath,userRequest){

return new Promise((resolve,reject)=>{

const callbackName = "geminiCallback_" + Date.now() + "_" +
Math.floor(Math.random()*100000);

const script = document.createElement("script");
let completed = false;

const cleanup = ()=>{

if(script.parentNode){
script.parentNode.removeChild(script);
}

delete window[callbackName];

};

const timeout = setTimeout(()=>{

if(completed) return;

completed = true;
cleanup();

reject(new Error(
"The backend did not respond within 210 seconds. The Apps Script request may still be processing."
));

},BACKEND_TIMEOUT);

window[callbackName] = function(result){

if(completed) return;

completed = true;
clearTimeout(timeout);
cleanup();

if(!result || result.success === false || result.error){

reject(new Error(
result && (result.error || result.message)
? (result.error || result.message)
: "The backend returned an unsuccessful response."
));

return;

}

const answer =
result.response ||
result.text ||
result.output ||
result.answer ||
result.result;

if(typeof answer !== "string" || !answer.trim()){

reject(new Error(
"The backend responded, but no AI-generated response was found in its result."
));

return;

}

resolve(answer.trim());

};

const params = new URLSearchParams();

params.set("callback",callbackName);
params.set("promptPath",promptPath);
params.set("userRequest",userRequest);

script.src = BACKEND_URL + "?" + params.toString();

script.onerror = ()=>{

if(completed) return;

completed = true;
clearTimeout(timeout);
cleanup();

reject(new Error(
"Could not connect to the Apps Script backend. Check the deployment URL and permissions."
));

};

document.body.appendChild(script);

});

}

async function generateResponse(){

if(!selectedFolder){

setStatus("Please select an assistant first.");
return;

}

const request = requestBox.value.trim();

if(!request){

setStatus("Please enter a business request.");
requestBox.focus();
return;

}

if(request.length > 1500){

setStatus("Please shorten your business request to 1,500 characters or fewer.");
return;

}

generateButton.disabled = true;
outputSection.hidden = true;
responseOutput.value = "";

setStatus("Sending your request to Gemini. This may take a few minutes. Please keep this page open...");

try{

const answer = await callBackend(selectedFolder.promptPath,request);

responseOutput.value = answer;
outputSection.hidden = false;

setStatus("Success! Your AI assistant has generated a response.");

}catch(error){

setStatus("Unable to generate response.\n\n" + error.message);

}finally{

generateButton.disabled = false;

}

}

async function copyResponse(){

try{

await navigator.clipboard.writeText(responseOutput.value);
setStatus("AI response copied successfully.");

}catch(error){

responseOutput.focus();
responseOutput.select();

const copied = document.execCommand("copy");

setStatus(
copied
? "AI response copied successfully."
: "Please select and copy the response manually."
);

}

}

select.addEventListener("change",updateSelection);
generateButton.addEventListener("click",generateResponse);
document.getElementById("copyButton").addEventListener("click",copyResponse);

initialiseStudio();

</script>
</body>
</html>
