# QA Testing On Nondeterministic Outputs

As applications that utilize LLMs to generate user-facing output become more common, the need to test the quality of LLM output has begun to rise. This becomes especially true when agentic tools go from a private project to a sold product. Issues with LLM outputs need to be caught in development not in production, but due to the non-deterministic nature of LLM responses it is incredibly difficult to write deterministic tests to check the quality of the output reliably.

This has led to various different solutions to try and evaluate this output, but most of them rely on other LLMs that have the same issues of non-determinism in how they score the first agent's response. Further these tools can be expensive and slow to run, making them a poor fit for a good development test suite. I was incredibly interested in doing research on what existing options are and if advances in decision model LLMs, which utilize a different foundational training method than standard generative LLMs, could open up opportunities for better output evaluation.

## Research

To research this topic I explored a collection of articles on the topic as well as doing a lot of my own experimentation.

#### Articles:

* [LLM-Evals](https://www.langchain.com/resources/llm-evals) by LangChain
* [LLM Evaluation Metrics](https://www.confident-ai.com/blog/llm-evaluation-metrics-everything-you-need-for-llm-evaluation) by Confident-ai
* [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) by Anthropic
* [Working With Evals](https://developers.openai.com/api/docs/guides/evals?api-mode=responses) by OpenAi
* [Jev-Cookbook: The Theory of Jev](https://github.com/paramjeetn/jev-cookbook/blob/master/THEORY.md) by Paramjeet Pradhan
* [Jev for Evals](https://deepeval.com/blog/introducing-jev-in-deepeval) by DeepEval
* [Jev-as-a-Judge for Agent Evals](https://www.langchain.com/blog/jev-agent-evals-langsmith) by LangChain

## Current State of the Art

Currently there are three core ways to evaluate agentic outputs.

#### 1. Human evaluation

 The first and most outdated is full human evaluation, where you run a suite of test inputs and have a human manually check every output and grade it. This can be an incredibly long process, especially when trying to frequently iterate the agent's prompts and tools. This often leads to a lack of extensive testing and may lead to notable bias in results due to the individual dev doing the evaluation -- it often isn't standardized for the whole team.

#### 2. LLM-As-Judge

The next, and most common way currently, is to use a pattern known as LLM-As-Judge. This is where you set up another agent with the task of evaluating outputs from the agent you're looking to deploy. OpenAi's Codex and Anthropic's Claude Code both include this as a feature in their CLI tools (though they are slowly being phased out). There are also tools like DeepEval that you can integrate with to do this testing. Using an LLM-As-Judge for evaluations is a much better option than human evaluation when set up correctly. It is much faster, it is more consistent between team members, and it can be run autonomously so it can be run more frequently when trying to fine-tune an agentic application.

There are still some major drawbacks though. Using an LLM-As-Judge can get expensive quickly. Unlike most other kinds of testing, you're paying for more than just the electricity: each test also incurs the cost of the LLM's input and output tokens. Part of this is unavoidable as it is what you are testing, but by using another LLM to evaluate the content you end up paying double just to evaluate. Secondly, API requests to the major LLM providers have a decent amount of latency. This usually isn't an issue but when trying to run a whole suite of tests, the time can quickly add up. Lastly, these models being used to judge are also inherently non-deterministic themselves and due to how they are trained the numbers they generate aren't truly an actual measurement.

#### 3. Decision-Model-As-Judge

With the release of Jev back in September this year (and other Decision models that have since released), a new option for evaluating LLM output opened up. Decision models differ in a few key ways from traditional generative LLMs. Firstly, they are trained differently. Traditional LLMs utilize a training method known as RLHF (reinforcement learning from human feedback) where a base model is optimized for human preference. Decision models, however, are trained using RLCD (reinforcement learning for calibrated decisions) which returns a statistical confidence in an answer. This means that a value returned from a decision model has a much more meaningful weight than a traditional model. These decision models also don't generate any text as their response, they simply return a confidence value. Due to this and the unique training method, decision models are much less computationally expensive and as such their token costs are dramatically lower than traditional LLMs. Lastly, decision models can process multiple questions in parallel from a single API request. This difference in approach greatly reduces the latency on responses from decision models.

These differences make decision models an ideal choice for evaluating LLM output. A few groups have started incorporating this into their own evaluation tools but it is a somewhat unexplored field as it is so new still. DeepEval's LLM evaluation tool is one example of a large scale implementation of this. They utilize decision models both alone and in-tandem with a standard LLM-As-Judge evaluation to refine their evaluation results. Tests from LangChain show that using a decision model for evaluation is more consistent than standard LLM solutions while being both cheaper and faster. Overall, it seems like using decision models for this is something the industry is incredibly interested in though it is too soon to say if it will stick around long term.

## Experiments
Because not many tools exist for using a decision model for LLM evaluations I decided to do some tests making my own. I have an agentic application I had previously built that was designed to generate unique Dungeons and Dragons items for shops that fit the setting and narrative. I had done some manual human testing on it to get better results but it wasn't perfect, so I wanted to make a proper test suite for it so I could quickly see how my changes to the prompts and tools influenced the quality of my output. I ended up utilizing Jev and TypeSafe's API to do this and it ended up being much easier than I expected.

#### Setup
First I created an account with [TypeSafe](https://typesafe.ai/) and added $5 of credit to my account.

Next, I followed the [quick start guide](https://docs.typesafe.ai/introduction/quickstart#code-it-your-first-request) and installed the SDK to make API requests with less boilerplate. For my experimentation I used TypeScript.

To finish the setup I created a new directory in my project called "Jev-Tests"
#### Writing Tests
In my new directory I created a file called "demo-test.ts" and added the following code:

```typescript
import { choice, noul, score, TypeSafeClient } from "@typesafe-ai/sdk";

const shop_response = get_shop_items() //Replace this with your output to evaluate

const client = new TypeSafeClient({ defaultModel: "jev-latest" }); // Reads TYPESAFE_API_KEY.
const response = await client.systemOne({
  state: shop_response,
  questions: {
    shop_type: choice("Which fantasy shop these items belong to", {
      smithy: "Items made of forged or cast metal",
      magic_shop: "Enchanted items, magical trinkets, blessed weapons",
      alchemist: "Potions and poisons",
    }),
    is_fitting: noul("The items fit in a 5th edition dungeons and dragons game"),
  },
});

console.log(response.answers.shop_type.choice);
console.log(response.answers.is_fitting.noul);
```

This test runs two questions, asking what type of shop the items belong to and if they would fit in the game in general. I intentionally left this very vague at first to get a feel for how well Jev responded, and I would encourage others to do the same when first learning how to query decision models. This initial test also doesn't assert or verify anything, it just outputs the response. This lets us verify that things are working as intended with a single output before we start using non-deterministic output straight from the agent we want to evaluate.

#### Fleshing things out
After some tuning, I added much messier code to link it to my actual agent and added more and more questions. I then weighted each question programmatically and took an average to get a score from 0 to 100, doing so gives me a quick view of how well my current agent setup is working. It would also be very easy here to set specific thresholds of scores that "pass" or "fail". I then wrote out 10 somewhat common cases to use as my evaluation suite and I was set to start testing and iterating on my agent.

## What I learned
The biggest thing that stood out to me throughout the process of experimentation is how much initial overhead there was to getting things set up before even writing the test cases. You have to be very thoughtful in determining your questions and the wording that you use in those questions. Once you have that setup done, however, it is really easy to add a bunch of unique situations and use cases. Further, I was really impressed by the consistency of the scores I received from Jev. Points rarely differed by more than 2 points when run on the same static output, but points did differ when the output was meaningfully different as expected. Further, having a proper way to programmatically test my changes to my agent really increased my capacity to iterate and improve my prompts and tools. The last thing I learned is that while querying Jev over and over again is incredibly cheap, this isn't true for querying my agent again and again as I iterated. I spent less than a cent with all my Jev testing while I spent nearly $2 on OpenAi tokens from my testing. So while the Jev cost was negligible, the repeat prompting of the traditional LLM wasn't. Overall I was very impressed by the capacity of a decision model as a judge of LLM outputs and personally think it is the best way to evaluate an LLM. 