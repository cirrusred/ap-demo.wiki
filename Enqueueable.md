# To @Future or Not To @Future, that is the question# 

Salesforce has long has the ability to annotate a method, to designated it as an asynchronous process.  But more recently (since 2015), there has been a Queueable interface added.



## How does Queueable Apex differ from Future methods?

Queueable Apex is similar to future methods in that they’re both queued for execution, but they provide us these additional benefits.
When you queue a Queueable Apex, you get a job ID, that can be used to trace it easily, which is not possible in case of future methods.
You can use non-primitive datatypes in Queueable Apex, like objects and sObjects, which is not possible in case of future methods, because it supports only primitive data types as params.
You can chain jobs, by calling another starting a second job from a running job, which is not possible in case of future methods, because we can’t call another future method from a future context.


## What is QueueableContext?

It is an interface that is implemented internally by Apex, and contains the job ID. Once you queue the Queueable Job, the Job Id will be returned to you, by apex through QueueableContext’s getJobId() method.


## How Chaining works in Queueable Apex?

Chaining allows us to customize the execution order of a set of jobs in a process.
let’s say there are N jobs, A, B, C and so on. We have a process in which A has to run first and gives output to B and then B runs and gives output to C and so on. So, instead of calling the individual Queueable Jobs explicitly, we can link the calls, logically within Queueable Jobs, as shown Below
`public class A implements Queueable {`
    `public void execute(QueueableContext context) {`
        `// Chain this job to next job by submitting the next job`
        `System.enqueueJob(new B());    `
    `}`
`}`
`public class B implements Queueable {`
    `public void execute(QueueableContext context) {`
        `// Chain this job to next job by submitting the next job`
        `System.enqueueJob(new C());    `
    `}`
`}`
`public class C implements Queueable {`
    `public void execute(QueueableContext context) {`
        `// Chain this job to next job by submitting the next job`
        `System.enqueueJob(new D());    `
    `}`
`}`
and so on...



Here are some resource to cover the difference between Queueable and @Future:
* https://medium.com/elevate-salesforce/interview-series-queueable-apex-3cf7f73e4543
* https://www.jamessimone.net/blog/joys-of-apex/future-method-callout-callback/
* https://developer.salesforce.com/blogs/developer-relations/2015/05/queueable-apex-future.html
* https://www.sfdcpoint.com/salesforce/queueable-apex-salesforce/
* https://salesforce.stackexchange.com/questions/165430/can-queueable-apex-jobs-run-in-parallel

