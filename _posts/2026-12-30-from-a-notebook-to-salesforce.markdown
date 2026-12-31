---
layout: post
title: "From a notebook to Salesforce"
date: 2026-12-30 15:57:23 -0600
categories: update
---

In [September], I wrote about the Social Media Agent I was building and how much more time I needed to spend planning the first version before asking AI to start writing code.

Well, we are now considering whether we need to build an app at all. =)

Even after the second revision, we would have had to rewrite a good part of the application to get it where we needed it to be. We learned a whole lot in the process, but we still have not completely solved the problem for the people who are going to use it. So we are looking at a couple of alternatives, either building a plugin or automating the workflow with [Make].

One project I did get into production was our AI SQO Qualifier.

My manager built the prototype in a notebook and worked with our leadership team to refine the prompt. My job was to get it from that notebook into [Salesforce]. The idea is to use the transcripts of our sales calls to determine whether an opportunity qualifies. Who has the authority to make the decision? What does the potential customer need? When do they need it?

The language model makes the call using a set of criteria we have tested internally. We also record the reasons for its decision on each of those three points.

I built the data model that brings together the transcripts for each opportunity, used Python and SQL to run the evaluations and store the results in BigQuery, and set up [Hightouch] to send them back to Salesforce.

I have to say, I am very proud of what this project is doing for the quality of the information we have in Salesforce. I have seen more complete records and more consistency in how we qualify opportunities. I think applying the same criteria to everyone and documenting the reasons for each decision makes the process fairer.

I also worked on an automation to review company information for tens of thousands of accounts in Salesforce. We improved the data in more than 15,000 fields across 10,000 accounts, added close to 2,000 companies we were missing and corrected the links between subsidiaries and their parent companies.

This affects how we assign sales territories and will give our reps better information to work with.

Doing this by hand would have taken years. Now we can run it on a regular basis.

Once you have an AI workflow running regularly, how do you know if a change to the prompt is an improvement?

Suppose the AI is having trouble with a particular case. I change a couple of sentences in the prompt, try it again and it works. Great!

What happened to all the other cases it was already getting right?

That is where [Braintrust] comes in. Every time we need to update a prompt, we now run a set of evaluations to see how the new version does.

#### Six years ago, I was taking the tests. Now I am giving them to the AI. And the funny thing is, we are both getting better. ;)

[September]: https://jqsfire125.github.io/my_blog/update/2026/09/06/ai-and-more-ai.html
[Braintrust]: https://www.braintrust.dev/
[Make]: https://www.make.com/
[Salesforce]: https://www.salesforce.com/
[Hightouch]: https://hightouch.com/
