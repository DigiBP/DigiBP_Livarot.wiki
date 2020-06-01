In the AS-IS process a lot of manual labor tasks have to be done and are even less technical, than represented in the AS-IS-BPMN-Process smulated here. This can slow down the process significantly and is a source of possible failures. There are further points of loss of time and loss of revenue, which can not be directly be shown in the process. Whenever the process continues to the next step or even changes pools, there is a time delay to be expected of at least some minutes, which can strech up to days. Especially when switching pools, which most often means postal services have to be included, the communication is delayed by hours to days. 

Almost the whole process can be interpreted as an manual labor process - which, for simulation and optimization purposes, is made runnable on an IT-system. [An example for such a IT-System and a tutorial can be found here.](https://github.com/DigiBP/digibp.github.io/wiki/Deployment-To-Heroku)

![AS-IS BPMN](https://github.com/DigiBP/DigiBP_Livarot/blob/master/modelling/examples/AS_IS.png)

**Roles**
| Name        | Description      |
| ------------- |-------------| 
| Customer      | Customer who applies for an insurance |
| Insurance Consultant      | Insurance Expert(s) with extensive knowledge about the field, whome handles the whole application process on the company side      |


The following list shows all the obvious **pain points** (excluding **improvements* that exist and can be addressed in the improvements (ordered by potential for improvement):
* Pain points within the AS-IS process by the time of

Improvements are further, not-yet identified pain-points or points of "quality of life improvements". Since this AS-IS process represents the existing state, "quality of life improvements" are seen as additional points whom are placed on the [*TO-BE Wiki-Page*](https://github.com/DigiBP/DigiBP_Livarot/wiki/TO-BE).

![](https://github.com/DigiBP/DigiBP_Livarot/blob/master/modelling/old_models/PP1_3.png)

**Edit Note: Image needs to be adapted regarding the numbers. "Generate business key" is not relevant for the busin ess process. That step is only needed to let it run on the server**

1. Search for the appropriate insurance type and fill out the insurance application 
- 	How does the customer know which insurance types exist an which one suits him?
- 	A customer might misunderstand what to input into fields or forgets to fill out fields
- 	A customer might enter an invalid value such as letters in an age field: "Twenty" instead of "20"

2.	Sending information (the Insurance Application) to the company
-	Everything needs to be done in person, for instance: the customer must ensure that the insurance company receives the application.
-	Communication is tiresome for the customer and not immediate
- 	The transportation of the application (Postal Service) or visting a company location might generate costs 


![](https://github.com/DigiBP/DigiBP_Livarot/blob/master/modelling/old_models/PP4_7.png)


4.	Insurer receives application
-	Everything needs to be completed manually, for instance: personal meetings, exchange via mail or other ways of communication.
-	Communication is tiresome and not immediate

5.	Checking for missing information
-	The consultant has to check whether an application is properly completed
-	Verification is needed to check, whether correct values have been provided with the application - according to company policy. Labour instensive checks are needed, which most often require little in-depht knowledge by insurance experts and which binds resources 
-	Data authenticity is required in this stage to prevent an unauthentic application and issues further down the process

6.	Requesting missing information 
-	After identifying missing or wrong information, the company needs to contact the customer. 
-	This resulsts in additional labour costs, binding of resources, postal service (or other communication) cost, time loss and potentially irritated customers

7.	Informing the customer about the status of their application 
- 	To keep the customers interested and to avoid frustration, the insurance company needs to continuously inform the applicant about the state of her or his application
- 	This process is not properly supportet by technical solutions and done manally. It is time and cost consuming and occupyies staff, which otherwise could carry out more productive and value generating tasks

![](https://github.com/DigiBP/DigiBP_Livarot/blob/master/modelling/old_models/PP_8.png)


8a.	Notice received about what is missing
-	In the case of missing information, customers are informed by the company and the application needs to be sent back to the csutomer.
-	The information includes which information isn missing, incomplete or wrong and needs to be adapted
-	Since this information might be confusing and there is no guarantee, that an representative of the company can assis the customer at the time, the customers needs to figure out what exactly is wrong
-	This process step and way of communicating is not user- nor customer-friendly 
-	THere is a huge lack of efficiency and time as well as opportunity to generate value is wasted

8b.	Fill out missing information
-	There is a chance, that the client will make further mistake 
-	Customers might get irritated and confused
-	There is a reasonable risk, that potential clients will go to the competition at this point

![](https://github.com/DigiBP/DigiBP_Livarot/blob/master/modelling/old_models/PP_9_12.png)


9.	Asses application
-	In case an application is ready for assessment, an expert checks the (potential) customer application accordiing to company policy
-	The consultant is required to be up to date regarding the policy
-	Humans errors are inevitable
-	Assessment's capacity from the human is limited, they can only handle a certain amount of policy changes and applications at a time, which means the task is prone to error.
-	There is the additional possibility of subjectivity by humans - consultants might (unconsciously) make decisions which are not properly based on the policy
-	Decisions are difficult to retrace and understand after some time - Since there are many points of failure, there is not one single, reliable point to fully understand past decisions. IT is also difficult to say if, at the time, current policies were applied.

10.	Rejection of the application
-	If the decision for an rejection of an application is made, the customer needs to be informed, which uses time and resources
-	In the case of an complaint, it is difficult to retrace the decisio, as the stepts to the decision weren't properly traced if at all

11.	Alternative is offered
-	There exist cases, where the insurance consultant can't allow the initially desired insurance type, but another type according to the risk group of the customer
-	Create an alternative offer whereby
-	An insurer has no insight on how high is the interest from the customer regarding the alternative offer
-	It takes time for the consultant to create the alternative offer
-	The consultant need to arrange a meeting with the customer to go through the offer

12.	Acceptance of the application
-	In case of application rejection, informing a customer about the status of their application nowadays still very manual. It takes time and occupying staff capacity to carry out productive tasks.

![](https://github.com/DigiBP/DigiBP_Livarot/blob/master/modelling/old_models/PP13.png)


13.	By the time when the client received rejection and the alternative offer, he or she is very unsure about the reason why the application has been rejected and what the changes are in the alternative offer. In the AS-IS process, this step is challenging since it's very manual and time consuming to follow up with the applicant.

![](https://github.com/DigiBP/DigiBP_Livarot/blob/master/modelling/old_models/PP14_15.png)


14.	In case the application has been received, assessed, and accepted, a physical contract needed to be printed and sent to the applicant.

15.	It takes time again to inform the applicant that the contract is on the way. There will be also chances that the applicant is not sure anymore whether they really would like to close the deal.

![](https://github.com/DigiBP/DigiBP_Livarot/blob/master/modelling/old_models/PP16_17.png)


16.	As long as the physical document has been sent and on the way to a customer, the insurer is missing information when and whether the customer will receive and sign the contract.


17.	Pain points here for the insurer are critical, we can't keep track of client activities unless we put in a lot of time effort. At the same time, we don't build up customer relationship here due to missing marketing activities by no easy access to electronic customer-files

![](https://github.com/DigiBP/DigiBP_Livarot/blob/master/modelling/old_models/PP18.png)


18.	Last but not least, the missing tracking tool on when or whether the client will sign the contract and send it back to the insurer for final registration is questionable. There can be chances that the client will never sign and return the contract.  


