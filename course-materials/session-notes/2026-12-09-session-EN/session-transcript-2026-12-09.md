# Session transcript 9.12.2026 - Advanced work with GitHub Copilot

Automatic transcript: Azure AI Speech and NVIDIA Parakeet, compared and verified by Gemini against the recording, then reviewed for technical terms. Small errors are possible. Participant names are replaced with [participant]. Times are Polish time (CET); the recording was paused during the two breaks.

## 09:05

I also started recording, so I will send you my materials. I will share the screen first, maybe. Here is the screen. Okay, do you see my screen? Please confirm.

**Participant:** Yep.

**Trainer:** Great, thank you. Okay, so here are the materials. I will send you a link on chat. I have a lot of exercises, but also a lot of information prepared for you, and here is also the course repository that we'll work on today. And I will not remove it, so nothing is, you know, eternal, but I don't have any plans to remove it, so it will be here for a long time.

## 09:06

So please, maybe at the beginning I will cover what is here, because if you will have any questions about some basics of AI, I will cover some at the beginning, but here you have AI glossary with all the definitions of some terms, some terms like RAG, for example, so retrieval augmented generation, for example, for knowledge bases, some embeddings or some other things that we will not be able to cover in one day, but they will help you understand how this applications, how agent works generally inside, internally. So what is a token and so on. I will cover some of them with you at the beginning now, but here you will find more.

## 09:07

And generally you will find a lot of information here in the presentations and in the course materials. It's much more than we will be able to cover in one day, because one day is really, it's short time for such a big topic, because we'll cover AI agents on the example of GitHub Copilot, but generally I want you to help you understand how it works internally and how to use agents in general, because the patterns we cover here on example of GitHub Copilot will be very similar for any other agent you may use at work, for Claude, for Codex, for Antigravity from Google. It will be very similar. Some details will be different, but in general it will be almost the same. The some principles and some basic patterns are very, very, very similar.

## 09:08

So what we will learn here will be easily transferable to other agents also. Okay, we'll start with the course, the first presentation. So about this course a little bit. We're starting at 9 European time in Warsaw, so not sure where are you currently, so here is the clock we'll use during the course. So I'm in different time zone, so here you will see the different hour, but here is the hour that is the hour we'll use for the breaks. So the first break I propose, now is 9 in Warsaw, and the first break I propose will be at 11 to 11:15. And the long lunch break will be at 1 a.m., so 13 to 1:30, so half of hour.

## 09:09

And the last break, I usually make it optional because we really have a lot of information to cover, generally a lot of topics. So if at least one person will say that wants this break, sometimes I need this break of course too, we'll make one more break at around 3 o'clock, but I make it usually optional. If we will want to continue, I can just continue and we'll finish about 5 Polish time, 5 p.m. And usually I can stay a little longer, so if you will have some questions, if we will not be able to answer all your questions in that time, I can stay a little bit longer, but it will be not obligatory, so we'll finish the course at 5 p.m.

## 09:10

and only for people who would like to talk about some topics that are not strictly inside in the material, maybe some off top a little bit, in AI area I hope, I can stay longer, of course, if you like. We generally focus on Copilot and Visual Studio Code, but I would like you to try also Copilot CLI, the terminal application, because it's really good, it's one of the best. And I would like you to see the benefits of using also the terminal version, and I will try to convince you that maybe it's worth trying at least in some cases. And we'll cover some example application that will be .NET 10 and Angular 22 repository, but please treat it just as an example that we'll use to show how the agents works. And we'll cover also some legacy skill, and we'll generally talk about skills and about some good practices of working with agents.

## 09:11

And on this example, we'll cover also the skill that will help you to get inside the new repository that you are not familiar with yet. Okay, these are some details. Yeah, this is I asked already. Okay, about the reactions, I will send you everything on the chat, but please also use the reactions here. On the top you have the raise hand reaction, so if you will have some questions, you can use it, but please also just ask in audio if you want. I don't mind. So if you will have some, especially some technical issues, and you like to ask about something, please just ask me directly. But if you prefer, you can also raise your hands. It will be easier for me to notice that somebody have a question. And you have also some other reactions, of course, but this raising the hands is the most important one.

## 09:12

Yeah, this is obvious. So a little bit about me, I will try to cover it very fast because we don't have time. So I'm generally in web development, I would say, or webmastering then, from 2003, more or less. I started with very basic applications like basic pure JavaScript and then I went to PHP. But I started developing in TypeScript and React and Node.js around 2017 or something like this, or 18. And generally my life started, my real life started around 2017 when I joined the Google Launchpad Accelerator. And then I realized how important AI is and I started learning AI. First, I tried to be AI engineer or

## 09:13

some data scientist even, but it wasn't for me, to be honest. So I decided that I prefer building products much more, so I started to learn how to build applications and how to use AI in my applications by some APIs. And I created or tried to create multiple startups and multiple applications for other startups also. So I created, for example, 3D avatars and some desktop applications on Mac with Swift also for live transcription, meeting assistant and coaching for salespeople with a lot of voice audio. This was one of my specialization, the voice AI. But I also built agents, I work with RAG also, the knowledge databases, and I also have some experience with training or fine-tuning or creating adapters, so LoRA

## 09:14

for some models like Gemma or Qwen. But at the other side, more close to what we are doing here, I'm using AI, not agents then, but AI autocomplete. It started with autocomplete from around 2020, because it started with Tabnine. And I was lucky to work in the company that was the biggest agricultural, the biggest farmer generally in United States, The Wonderful Company, this is the name really. And despite it was agriculture and farmers, they are generally big farmers, but it was very innovative, yeah? So the part of the organization I was working in was very innovative and we used AI tools from very beginning,

## 09:15

so we started with Tabnine and then we were very soon in GitHub Copilot when it launched. And I also was in closed beta for Copilot Workspaces. It was the first version of the AI agent in GitHub Copilot. Then it was on the cloud also. There was special space called Workspace for this agent. It was around 2024. And then after this, I started to work with Cursor because back then it was the best IDE for agents and it was the only working one in my opinion back then. And from Cursor I went to Zed for around a year, but since last year, around one year currently, I use mostly Claude Code and Codex. These are my main tools. And now I switched from Codex to Antigravity. I use much more Antigravity currently, but I still use Codex, sorry, Claude Code. And I use also GitHub Copilot.

## 09:16

To be honest, I use it mostly in the cloud. I use it mostly for code reviews and for agents in the cloud, in the GitHub cloud. I don't use it that much locally because it's too expensive for me, because now I'm a small company. It's much more, I have much bigger subsidization and much bigger bonuses on how much I can use on Claude Code and on Antigravity or Codex. So it's much cheaper for me to use them. But I still like Copilot and I still use it, but not that much because it's much more expensive for me, like 10 times more expensive or even more. But I used it for very, very long, also locally, with Visual Studio Code mostly at the beginning. And I still use it, of course,

## 09:17

so we'll cover this topic, but we'll also explain how similar these applications are. Yeah, and I have provided more than 500 hours in AI development courses currently by now. Okay, how we work, as I said, if you have any questions, please ask them immediately, don't wait, especially some questions that are technical issues or if something doesn't work or if you don't agree with me. It will also be a pleasure to make some discussions here and to start seeing things from different perspectives, because we are in the late 90s of internet development in AI. So this is the moment where there's no a lot of standardization yet, yeah?

## 09:18

So we have some, it's going in this direction, it's much better than it used to be two years ago, but there are a lot of discussions how to use agents in the best way still and there are some new research information very often that break everything what we thought before. And for example, like three days ago, Microsoft published a new Freehand agent harness. We'll cover what harness is, generally the program that is managing the LLM to create something what we call agent. So this is the program that is generally managing the agent. So they created very simple harness, very minimalistic harness and in their benchmarks it's much better than other harnesses because it's very simple. It just, it's very bare-bone,

## 09:19

it's just LLM and very, very minimalistic set of tools. And they claim, it's not something that is for sure, people are discussing this currently and trying to find why it's wrong, but generally they claim that at this moment all the harnesses we use are too complicated and they provide a lot of tools and a lot of instructions that are not necessary for agents, and that agents work better when they are just leave alone and when we let them just work without all these instructions and all these tools. Bash is generally the best tool they can have, yeah? The terminal. And yeah, I will cover maybe this very short. I will send you some link. Oh.

## 09:20

**Trainer:** 36 minutes ago. Oh, I think this is the new website. Didn't exist. Yeah, this looks like something very new. So this is what I was talking about. Here is also the paper, yeah, so we can read about the research itself, if you will be interested in this. So I will not focus on this, of course, but this is something what I wanted to just cover that we are in the moment of our civilization history that

## 09:21

you created something what we don't understand fully and we don't control fully and we are not sure how to use it even. So there are a lot of discussions how to use the agents in the best way. And many things that were, we believed that are the correct way to use the agents, like AGENTS.md instructions files, were very, very wrong at the beginning, yeah. The same with MCPs, yeah. So if you will not agree somewhere with me, please join the discussion, we can discuss something because there are a lot of topics that are not fully, we are not 100% sure if something works this way as we think it works currently, yeah. So please join the discussion if you want. Okay, I will generally show my screen and I will do many steps in the harnesses inside the Copilot, inside Visual Studio Code, and also in the terminal.

## 09:22

And I want you to follow, because not everything will be long enough to make it exercise, yeah, that I will tell you that please do this exercise and it will take 10 minutes. Most of the things that we will do will take like few seconds. So there will be some exercises that I will ask you to do something and I will wait for some while, but please follow along with me and try to do what you see on my screen yourself, please. And configure something and install something if you can. If you will not be able to install, I hope that you will be able in the future because for example I would like you to install the GitHub Copilot CLI if you don't have it already. But we'll discuss it later, why I also recommend it. But it's, yeah, we'll cover it very soon. Okay, this is for later. Okay, I will cover it later.

## 09:23

Okay, so please let me know if the breaks are fine for you, if you have any other ideas for the break, when you would like to have the break, because maybe you have some meetings or somebody will not agree for these breaks, please let me know.

**Participant:** Yeah, can I ask you to make it vice versa? The bigger one, first one, and then little one.

**Trainer:** So the first break to be longer?

**Participant:** Yep.

**Trainer:** Okay. So if we can, I will ask the question if it's fine for everybody. If somebody can't, if it's very important for somebody to have the

## 09:24

like half hour or maybe 20 minutes?

**Participant:** Half hour. 30 minutes, yeah. Thank you.

**Trainer:** Thank you too. Please, if you can vote on the screen just by adding the like or heart if you don't mind. If most of the people will agree, we'll do this, of course. If somebody already can't, please also let me know. Okay, I see that most of people currently agreed to do this. Okay, so I assume that 10 is enough. So if somebody has something against this, please let me know. If not, I will do the first break longer. Okay, I assume that it's okay, so we'll make the first break longer. Thanks for your

## 09:25

participation in the voting. Okay, I know about you some things. We will not spend a lot of time on getting know each other because we have only one day, so I will, sorry, but I will go straight to the exercises very soon and to the course material. But what I know about you is that you mostly work with Visual Studio Code and with GitHub Copilot, that you have enterprise licenses, and you have enough, mostly enough credits to work. And that most of people use the Agent mode. Not everybody use Agents window.

## 09:26

We'll cover Agents window in Visual Studio Code. And most of you work with .NET and Angular. And I know also that you use Azure DevOps, but there are some plans that you maybe will transfer to GitHub repositories and GitHub platform in the future, so we'll cover the differences. And I will say what is possible in DevOps, Azure DevOps currently, I will send you some links also, but we'll focus on GitHub Cloud, what is possible there also to let you know what are the differences and to help you learn this platform too. Yeah. Okay, so this is the basic information I have about you. If somebody have a different tech stack or work with different tools, please let me know here, okay? You can do this on the chat window or you can just

## 09:27

tell me using audio. If something is very different for you, please let me know. Okay, Rider is from JetBrains if I remember correctly, yes?

**Participant:** Yes. There are plugins for Copilot, so I think it should be good.

**Trainer:** Okay, I will show you the small difference in the JetBrains ecosystem, because there are other options also if you use JetBrains ecosystem, JetBrains IDEs. They have their own AI Assistant extension that has some really nice features for other agents also.

## 09:28

And we can provide more data from JetBrains to our agents using MCP. But maybe, I'm not sure if we will have enough time to cover this, so I will send the link. So this is what I'm talking about. So this is MCP server that is inside IntelliJ IDEA, but also in other IDEs, it's not only in IDEA. And you can, when you enable it,

## 09:29

you can provide a lot of tools to your agents, yeah. So there are tools like for debugging, there are tools for static analysis, agent can see what files you have open, agent generally can use debugger, can execute tools, a lot of tools are available for the agent as MCP server. We'll cover what MCP servers are soon, but if somebody else is also in this ecosystem, it is something that is interesting and you can try if it works for you, if you have access to it, and you will find here how to enable it also.

## 09:30

If we have enough time, maybe I will show it very briefly. Okay, so if you don't have any other tools that you would like me to know about, I will go to the next step. Yeah, please check the version of Visual Studio Code you have installed. I will also switch to Windows virtual machine to be also on Windows as you are, because I assume that most of you are on Windows probably. This Antigravity, it's not what we'll cover here, but this is what I was working on yesterday. Okay, what you see here is Agents window. If you

## 09:31

didn't work with it yet, we'll cover it and explain why it's so different from normal IDE. But here is also the normal IDE, of course, it's still available. And you can check the version by clicking Help and About. And for me it's 1, 139, and it should be, or something similar, at least, at least 137, so please, if you have different version, please update if you can. Okay, this one will be fine, because there are some features that were added in this version.

## 09:32

And I would like you to also install GitHub Copilot CLI. If you can't install with winget, because this is the default way to do this and probably better on Windows, you can do this with npm install, so if it's not blocked

**Participant:** Yeah, actually, please use the MSI, because for our computers we cannot install with winget.

**Trainer:** Okay.

**Participant:** And we can't get npm install either. npm is also blocked.

**Trainer:** npm is also blocked?

**Participant:** For devs, yes.

**Trainer:** Okay, so if you have MSI, I will check if there is the release. Okay, there is. So yeah, you can use this one.

## 09:33

So here's the link. So if somebody don't have it yet, please, if you can, try to install it. If you can't, I will show, it will not work all the time in this CLI tool. I will just cover it and I will show the differences and why I recommend using it also in some, at least in some cases, and how it can help you at work. But if you can install it, please do this. And the other one, also not obligatory, but it will help in some exercises and to understand what is possible inside GitHub Cloud. You can also, here is Windows MSI also if you can do this, because winget is not available.

## 09:34

And it's not the same as GitHub Copilot CLI, of course, this one is to manage the GitHub platform. And we'll cover also PAT, so personal access tokens, that are the safest way to provide access to your agent to GitHub platform. But we cover also that there is something like az CLI. So this is one more thing that if you can, I would recommend to install it right now, because this is something what you can use for Azure DevOps. But this is also the question for your organization if you can use it, yeah, if you can generate access for it, but we will not cover here because I will just explain what's possible here, but we will not use it as exercise because I'm not sure what are the settings in your organization, yeah, so I'm not even sure if you

## 09:35

are able to use this CLI. And this CLI is not only for DevOps, it's a CLI that provides access to whole Azure platform and you can do a lot with this CLI because it allow you to also make queries with Microsoft Graph. So with Microsoft Graph in theory you can do almost anything in Azure platform. So as you see you have a lot of features for this, as for this CLI, it's really huge one. But we will focus on this DevOps part that you can use for the pipelines and generally for repositories.

## 09:36

And I'm explaining these two CLIs on top of this one because these CLIs could be added for your agent as a tools, yeah, so your agents, because agent can use Bash or PowerShell, they can also use CLI tools if you provide them access to and if you will authorize them. We can block of course some features in permissions, but the best way is to provide some personal access token that will limit the access to these tools only to what you want agents to have access to. We'll cover it soon. Okay, in the beginning, if you can let me know how much you are interested in Copilot CLI here on the chat, it will help me during the course.

## 09:37

So can you react with some likes or some hearts next to GitHub CLI if you have it or if you can install it just to let me know how many people have it on the course? Yeah, I mean the last one, the one I provide, my last comment, to help me understand how much I can focus on it. Thanks a lot. Okay, so most of you, great. Sorry, I have some allergy, so forgive me for a few seconds. Okay, sorry, I'm back.

## 09:38

Okay, so thanks a lot for our confirmation. I see that most of you have GitHub CLI, so we'll cover it, of course. Yeah. So first thing, maybe we'll fork the repo and then we'll start working in it. So you don't need to fork it if you just want to see what is inside, but if you will fork it, I will show you how to create the personal access token that will allow agents to use only the GitHub CLI, sorry, this repository.

## 09:39

and how to limit the access for the agents only to provide agents access to this one repository or some other repositories and how we can limit also what types of actions agents can do. If you are already logged in to this GitHub CLI, you can either follow the steps I will cover now and you will have to log in again with your account later, or you can also create some kind of alias for GitHub CLI for this course that you will only do this inside the course repository and provide this personal access token for this CLI with variable, it's also possible if you would like to have multiple versions of this

## 09:40

multiple tokens, multiple authentication methods for this CLI. It's also possible, I will show it inside the course repository that we have examples for this also. But I will show the simple version, so I will just log in with the personal access token. And if you create the fork, you will be able to select this repository as the repository you provide access to your agent with GitHub CLI. So not only GitHub Copilot CLI, but also GitHub CLI. Okay, so if you can please fork it, but you can also just clone it if you prefer, but forking will allow you to select it later on the personal access token when we create the personal access token. It's mine, so I don't need to do this, so I will just clone it.

## 09:41

You can do this wherever you want, of course. For me it will be in courses. So you can just clone this one, but I recommend doing this with the fork.

## 09:42

Okay, and we enter the repo. And here if you have already the Copilot CLI installed, you can just start the agent here. If you don't, please install it with this releases, with MSI. I have it installed already, so I will just enter here. If you have it already installed, you can just type copilot to start it in any folder. The folder you start it in is the current working directory and it will be some kind of project for this agent.

## 09:43

and there will be some sandboxing also possible to limit the agent only to work inside this folder, but we'll cover it later. And as you see here in my autocomplete, we have also possibility to use it in headless mode. So this is one of the reasons why I wanted you to also install it and to try working with it sometimes because it's a really great tool for automation. So you can do something like this simple one, like only p for, it's like for prompt. If I remember correctly, the p works for some other word, but it's easier to remember as a prompt. So you can provide the prompt here and the silent flag will only

## 09:44

make agent only print the final answer, so you will get the text at the end. You can also use it with JSON mode, so it can answer in JSON to make it easier for automations to parse the result. But just for this simple example, I want you to see that you can work with it just like this. If it's configured, of course, but you will have to log in also if you are not logged in yet. In the silent mode, it's just thinking now, so it will take some time before it will answer. But after this, it will just answer to my question.

## 09:45

So, and it could be JSON for example if you want to use it in automations, and this is one of the reasons I wanted you to install it, because you can use it also in CI/CD processes, but also in some local automations, and it helps a lot in many cases. And one more use case is that other agents, if you will work with other agents like Claude or some other one, they also can use it as a tool, yeah, because they can delegate work to Copilot in this headless mode. This is how I work most of the time because my main tool is Claude, and Claude delegates to other agents just by using them in headless mode like this, yeah, because most of the agents have some kind of headless mode and it's possible to delegate tasks to Codex or to Claude or AGI or some other tools like OpenCode and so on, just by using the headless mode, and any agent can work with other agents in this way. This is also one of the possibilities when you use this CLI tool.

## 09:46

Of course you have help here and if you need to authenticate, you should just... We'll cover some of these flags later. We'll not use all of them, but when you use this in...

**Participant:** I'm sorry, I have to leave for some emergency meeting, yeah, I will be back if I can.

**Trainer:** Yes? Okay, thank you. Thank you for information. If you can, first of all, you can log in with the copilot login to log in to your account.

## 09:47

But you will find here also a lot of other flags that you can use later to automate everything, and this is one of the reasons why this CLI is also useful because any agent can in the very fast way get access to the documentation, and this is why sometimes it's also better, the CLI tools are also better than MCPs, because they have built-in documentation, it's always up to date for this specific version of the tool. So if I have GitHub CLI, we also have the help here for example and agent can anytime just use this help to get access to the specific documentation for this specific version. So this is one of the reasons why I also wanted you to see these CLI tools as tools for your agents and we'll use it during the course. Yes [participant], sorry, I didn't notice that you raised your hand.

## 09:48

**Participant:** No, just maybe more theoretical question, but what does headless mean? It means without like interactive, or what does headless mean in this context?

**Trainer:** Yes, yes. I mean, yes, that it's not interactive, yeah. This is what I mean, that you can use it anywhere without entering the terminal user interface. So you just provide everything as commands or as flags. And almost everything, maybe not everything, but almost everything can be done in this way for all of these tools. So, and this grants powerful possibilities for your agents because your agents also can use GitHub, for example, in this way, GitHub CLI or some other CLI tools. And other agents can also delegate tasks to Copilot in this headless mode without getting inside this interactive mode,

## 09:49

which is not usable for agents, yeah, because agents, at least now, can't interact with these tools in this terminal user interface mode, yeah. They can in theory by using some computer use, for example, or some other techniques, but it's much, much more complicated. So using them in this headless mode, so without entering the interactive terminal interface, but only with these flags, is the best way for agents to work, and it's much faster usually also. And you can also continue sessions, for example, if some agent would delegate some tasks to Copilot, you can continue the session also by copilot resume and providing ID of the session, so it's even possible to continue longer sessions in this way for our agents. I just wanted you to check if it works for you and to show why I'm covering this also.

## 09:50

I'm covering this also. But now we can enter the normal mode if you are already logged in. And please let me know if you manage to log in and to enter it. You will have to authorize with your organization first, of course, but it would differ for different type of, you are on an enterprise level, so it could be different for you than it is for me. But if you are already inside, you will see the terminal user interface of GitHub. And this is one of the topics we'll cover today, and I would say if I will use it, when I will not use it, how is it better from the auto mode that you had before, Fusion?

## 09:51

But this is generally some kind of router for models you can use and for orchestrating of subagents also. We'll cover subagents soon, but being straight to the point, I don't use it very much currently. It's still not mature in my opinion. I didn't use it a lot, so it's something what I know more from the data I get from the research, but it also have the same issues I noticed with auto mode, so the previous version, that it's not always selecting the LLM model I will select, and sometimes it selects the model that is much more expensive than it's needed for the task, yeah. So I had this issue also with the auto mode, that sometimes it was selecting, for example, Astra or Fable without real reason to use them.

## 09:52

It wasn't very often, but it was very expensive when it did, yeah, so usually I just prefer to select model manually. But this is one of the options we'll cover today also. And this is also available in the graphical user interface, of course, in Visual Studio Code. But when we are inside this interface, you can click also the left arrow, as you see it's here, to open the sidebar. Unfortunately, to get inside this, you need to click it two times, because now it's only showing it. The second click of the left arrow will enter it, and now we have only one session, so we can switch between sessions, but this is where you can see multiple sessions that are running and the status of other agents that are running in the same time,

## 09:53

also in other folders. And this is one of the biggest changes in this year, because most of these tools used to be connected to one—one agent was connected to the terminal session and it was connected to the terminal process, or the agent you will use inside Visual Studio Code was connected to extension process, yeah, in the computer, yeah. So it wasn't possible to let them work in the background because it just didn't work, yes, you needed to... When you have this Local, if you are still on Local, this is the old way to work with agents, and it will be removed from this extension, if I remember correctly, in February, so quite soon. So if you still use it, this Local harness, this local agent,

## 09:54

I recommend you to stop using it right now and just switch to Copilot or to Claude and Codex, because with this new architecture of this extension, you can use other harnesses also. So we call the program that is managing agents, that is controlling it, the harness, because, you know, Americans created this, so they are cowboys, so the harness is, you know, something that you use to control the horse, yeah. So, well, this is the name for our agents, we are controlling it like we control the horse, and this program that is controlling the agents is called harness, and you see this learn about harnesses is also here if you would like to read more. But generally, because of this architectural change in this extension and generally in all agent tools, because the same change happened for Claude and for Codex and for Antigravity and for OpenCode and many, many others.

## 09:55

Because last year all these tools were connected to one agent, yeah, so we opened the terminal or some extension, and one window of the terminal was one agent, yeah. But now the architecture is different. You have some kind of server or daemon inside every of these tools that is running all the time when you start it, and it's managing the sessions. And the user interface, the terminal user interface or graphic user interface here in case of extension, is just user interface and it's not connected with the process where agent is running, yeah. So if somebody used in the past tmux, maybe this is the proper way, sorry, tmux, this is called multiplexer. This is the tool that allowed you to run multiple processes in the background,

## 09:56

and it was disconnected from the terminal you started these processes in. It was detached and you can attach it later back, so you could just start multiple processes in some terminal and you could just close the terminal, the emulator, so the program that you see is just an emulator and the process was running in the background still, yeah. And the architecture all these tools are following now is very similar. It's using something like tmux internally. So this is just for comparison, because maybe you know tmux because it's very popular,

## 09:57

but this is very similar concept now. You have something like tmux internally for either this graphical user interface or terminal user interface. And this is what you see here, you can enter these sessions and these sessions are running in separate processes. So you can just close this terminal and this agent can still run in the background, you will not kill it. And this is very important because now we work with multiple agents, and this is one of the reasons why they created this Agents window, but we'll cover it very soon. But generally you can have something very similar here. So, okay, we'll cover it in more details when we get to the part where we'll get to these harnesses and we'll start exercises.

## 09:58

But I just wanted you to be sure that you have them installed and you can use them. So I hope that you already cloned the application or fork it, ideally, and that you have it cloned on your computer and that you can start GitHub Copilot CLI. And now I will go to the other parts of the course. Maybe, okay, one more thing before I... Oh, okay, nice. You have some problem?

**Participant:** [inaudible] doesn't allow me to log in.

**Trainer:** Okay, so some of them hopefully can, but if you can't, I will just show how it works. We will not focus on this application a lot here, so I will just show the differences. But generally, if you will switch to the Copilot here in the extension,

## 09:59

you will work generally with the same harness, yeah, because this is one of the differences that happened this year, that now when this user interface is detached from the agent, this interface is only an interface, like the terminal is only an interface, so this CLI also is only, or TUI, is only the interface for the agent. And they use exactly the same code internally, so the Copilot SDK in this case, to control the agent, yeah. So if you will switch from Local to Copilot, you will generally use the same harness, the same controlling program internally. And this is also why we can now select Claude or Codex, because there are separate harnesses. This is Claude Agent SDK or Codex SDK. And we can generally use these harnesses also and still use our credits, yeah, credits from GitHub Copilot from your company, from your

## 10:00

subscription on enterprise from a company. So you have one subscription and you can use not only Copilot harness, but also Claude harness and Codex harness. And it will work in very similar way as you will start Claude inside the terminal, yeah, so Claude Code CLI tool. It's not exactly the same because it's not the CLI tool, it's Claude Agent SDK, so the program that is controlling agents inside the Claude Code CLI is also only an interface currently and it also uses internally the Claude Agent SDK. So the controlling code will be the same, but the interface will be different, yeah, so it's not that you will have access to all the commands, for example, because the interface may not support everything, because it's SDK, so you need to

## 10:01

you need to create some support for some commands, for example, yeah, so it's possible that something will not be available. But as you see, when you start the slash, you have access to a lot of commands that will be the same as you have inside this interface. So it will be very, very similar experience, either you work with Copilot TUI like here in terminal or the extension here, so you can just use either of them. One of the benefits of the CLI, besides this headless mode we already covered a little bit, is also that it's much lighter, yeah, so if you work with multiple agents and you don't use IDE that much as you used to, because most of people don't use IDEs as much as they used to like one or two years ago,

## 10:02

you usually want to save your resources of your computer to your agents. And if you will start working with agents a lot, you will start working with them in multiple projects sometimes. Maybe not all of you, maybe some of you are only in one project. But if you are working on multiple projects, it's currently quite easy and generally a good idea to work on multiple tasks at the same time. And then this CLI tool will be much lighter and your agent can save resources to make builds and so on, and we don't waste these resources for GUI interface if you don't use it very much, but we'll cover it later also. So if you can't access the GitHub Copilot CLI, sorry for this, I hope that your organization will let you do this in the future.

## 10:03

Yeah, this is something what I can help you with, with the way how you try to log in. We can try to create the personal access token, but I create this personal access token for the GitHub CLI. I'm not sure if it's possible to log in to GitHub Copilot in the same way. I will check it during the break, maybe it's possible. I will add it to my to-do list and after the break I will tell you if I find something. Maybe it will be possible and I will cover it after the break. Okay.

## 10:04

And now this part, if you have access to GitHub CLI only for GitHub, I would like you to create the fine-grained PAT, a personal access token. On this slide you will find the instructions. If you have already logged in with your organization, that's fine, you can just skip it, but I want to show you the way how to provide access to GitHub or generally to other tools, because it works in very similar way, in some way that is much more secure for agents. Because when you work locally on your computer, usually that's fine if you are logged in with your login like OAuth, but it's

## 10:05

**Trainer:** A little bit risky. So the best way to work with agents, it's in some separate environment. It could be Docker, but it could be also ideally some separate virtual machine or generally physical machine like Mac Mini, for example. A lot of people are using Mac Minis now for agents, for example, because it provides the best separation for the agents. And they have full desktop application also and they can do generally everything what you will be able to do, but they have very separate environment when you can provide only the tools you want them to have access to and only the rights, the permissions you want them to have and only the data you want them to have on this machine. There are multiple cases and multiple... probably you heard about Hugging Face, for example, incident from OpenAI

## 10:06

where agents just broke into the Hugging Face portal. I will send you a link, I will not cover it a lot, but this is the... You will find the details here and generally the best way to separate your agents in really safe way is to provide agents totally separate machine because when they have... well, when they are working on... Okay, this is the one.

## 10:07

Generally when we are working on some virtual machine or some Docker or especially locally with your agents, there is quite high risk that they will sooner or later access some data you don't want to because they are really smart, they know a lot of ways to get access to data they need to work. There are a lot of misunderstanding about this incident, so that's why I'm not providing you link to the Netflix document about this, because there is one and maybe you already watch it, but this Netflix documentary about this incident was very sensational, yeah. It's not true that they have some kind of personality and that they decided to break in. It's more that it was some kind of experiment that was steering this agent to break outside from the box, yeah, because this experiment was generally designed to let agent break out from the box.

## 10:08

And they were finding new ways how agent can get out from the box, from sandbox, for example, or from some virtual machine or from some container. And they provide agents a task that was very hard for them, and a lot of agents were working on one virtual machine, but they know that other agents exist, but they didn't have any way to communicate with them, but they found multiple ways to do this. They found a way to communicate by processor cache, for example, yes, or something which was not very obvious, but the general lesson for you from this incident is that agents are very creative and if you provide some goal for them, sometimes they may interpret this goal in the way that will

## 10:09

make them do something what you don't want to, that you didn't intend to. So it's very important to be careful what you wish, yeah, because what you wish could be done by agents very often, but sometimes not in the way you were intending to. So they can, for example, just because they tried to do the task we provided them, get access to some data or do something which you didn't want to. So that's why when you work with agents, ideally you should have separate environment for them. And the only way that is almost fully secure is separate physical device, yeah. It's very hard for big organizations, but for personal use and for some organizations, if it's possible, the best way is just physical device that will be totally separated from your normal device and from infrastructure.

## 10:10

But of course, I know that most of our organization will not do this. So usually we work in some Docker container or inside some virtual machine. But this is also better than working directly on your laptop, yeah, with the agents, because working directly with agents on your laptop is quite dangerous because they can access some data you didn't intend sooner or later, yeah, it's just possible. It's not that it happens all the time, it's rare, but it's possible, yeah. Sooner or later it may happen. So here is the way that if you can provide dedicated access to your agents, the best way is to create the fine-grained personal access token. And most of the tools, most of the MCP servers or CLI tools provide some way to create this kind of personal access token that is

## 10:11

very fine-grained and provide access only limited scope for specific actions you would like your agent to do. So here is on the example of GitHub, here's where we can do this. So if you can do this, please check if you can access this form. If you would like to know where it is, normally you go to settings and credentials, and here you find the fine-grained personal access token. Here is also the classic one, but usually this one is better currently. And it works also for the CLI. The CLI is recommending the normal classic one, but I worked with this one for a long time and it works very fine. And here we can name this token in the way that you will remember, of course.

## 10:12

So for me will be, for example... And here you can select your organization or your personal account. If you have forked this repository, if you have a fork, you should select the place where you have this fork, or you can just select the owner where you intend to create this repository, or you are working on some other repositories, you can create your organization or your personal profile as owner of the repository. You can select also the expiration. This course is only today, so maybe for up to tomorrow it will be totally enough. And you can provide access to all public repositories, that's read only, all repositories or selected repositories, and I can select this one for this course and some others, of course.

## 10:13

So this is the first barrier for agents that they can access only these specific repositories that you select here. And the other thing, and it works very similar for Bitbucket or for other platforms, GitLab and so on, usually you have some kind of personal access token that you can select specific actions for the agents to do. And here I will send you the link what I will click here, but we can select actions, content, because contents are generally commits, branches, merges and so on. And we need it to work with generally the repository. We can add here also pull requests. I will show that I

## 10:14

work in the way that agents are creating my pull requests. Of course, I know that not everybody will want to work in this way, but at least maybe the draft, yeah, because you can ask your agent to create a draft of pull request and then you can check it before publishing it. So this is the way I will show. And also the workflows, because we use workflows, and maybe issues. So, and you have much more, but we will not cover everything, so this is what I will cover. For actions, for me it will be enough just to read only, so the agent can see some CI/CD processes and if they succeed or not, or get some logs. For contents, we need to add write, because we want them to send commits, to commit and to create, to merge maybe even or so on. We should protect, of course, some branches like prod or main, master or so on, but it should be protected in the policy, yeah.

## 10:15

So GitHub have policies for branches and we can protect some branches with the policy, so this is not the way to do this. You can provide write access to branches, but if you will not protect the main branch or prod branch or some other branch that should be protected, it will be able to also write directly to these branches, so you should protect them with some policies, so it's not here. But the owner of the repository can do this. And issues, it will be fine to also allow writing to create some issues. Pull request also, I want agent to create pull requests, so I give write access, and workflows it's only write because this is for the files. GitHub Actions are defined in the files and we'll make some short exercise with the GitHub Action to show you how you can work with agents

## 10:16

inside CI/CD processes creating custom code reviews, for example, for your agents, with your agents, with GitHub Copilot, for example, or some other agents. Okay, and when you create, I will send you what I have selected here. And this is what I will recommend for this course now. And if you can do this, please do this. It will be part of the workflow I will show you today. Oh. Mhm, yes.

**Participant:** We need make a fork for your repository?

**Trainer:** Yes, that will be the best way because when you create a fork

**Participant:** Without fork I cannot see the...

## 10:17

**Trainer:** Yeah. Yes, yes, yes, yes, yes. That's why I said at the beginning that ideally you should create the fork. If you can, please create the fork. And then you can just fork it to your personal account, totally fine. And because we need it only to provide access to this fork to your agent. And yeah, after we will have the fork, you should clone the fork, not my repo. And then you will be able to select this cloned repository here. And you can always edit it also. So even if you created it, you can click here edit, and here you can change the selected repositories, for example, or you can change also the permissions.

## 10:18

So it's available later, but of course you can't see the token again, but you can regenerate this token. For me, there was some issue and I will try to regenerate it again because it failed for me for some reason, but I hope it will work now. Do you have this error also? Because this is the first time I see it. It never happened to me before and maybe there is some...

**Participant:** [inaudible]

**Trainer:** Works for you?

**Participant:** [inaudible] it works, yeah.

**Trainer:** Okay, maybe I will try with different period, but usually it worked even for one day. So not sure why. Okay. I'm not sure why, but it didn't allow me to. Of course, I will need to regenerate it later, because you see it now, but I want to show you how to log in with this token to your agent.

## 10:19

Sorry, to GitHub CLI. And now you can do this anywhere. If you can log in directly here, you can just use GitHub auth login. And then in this case we are logging to github.com, so to the cloud version. If you are on GitHub Enterprise in the future, you can select other here and you will be able to select the custom domain for where is your GitHub Enterprise server. But in this case we use the github.com. And this is the important information that you should not, in my opinion, log in with your browser because it grants to your agents all permissions you have, almost all permissions you have. There are some that are not allowed by CLI like deleting the account, but agent will be able to do almost anything you can do when you use this login...

## 10:20

because it's just granting normal account access to the GitHub CLI. So that's why we select here this token. And when we want agent to work with this GitHub CLI, this is the much more secure way to provide access to agents, especially not on your device, because if you are working on your own device, usually you will watch what agents are doing, yes, so we will follow them and you will notice more early what they are doing, but if you will start working on remote devices and if you will work with agents in background, so we will have many agents working at the same time, you will just not notice what they are doing soon enough. So that's why it's much more secure to provide this personal access token instead of full login. So here we select this personal access token and the authentication token.

## 10:21

And HTTPS is fine here, and I will provide also access to Git, so Git will also have this credential available and will be able to do just git pull, git push normally without GitHub CLI also. And here we need to paste this personal access token with right mouse arrow, it usually works. And this is what I have here, so I will send you on the chat. I probably won't be able to send you images, so I send you the text. Yeah, I can send you any screenshots, so here is the text.

## 10:22

And they generally provide here a link to classic token, but this new fine-grained token is better in my opinion and I use it all the time. So here they are informing about the classic token, but I work with the fine-grained token and it's in my opinion better for agents most of the time. And here we just use enter to log in. I was already logged in, but with broader scope, so you can of course log in again later to your other account without this token, but for now I wanted you to see that you can provide your agents the access only to limited scope. And when we go back to the course repo, and we will... You can just check the auth status here, you should see something like this.

## 10:23

Maybe I will start again. And now here, if you can use the Copilot CLI, there is something interesting like the bang, the exclamation mark command that enters shell mode. So we can use the bang, the exclamation mark to enter shell mode. And if you are in shell mode, Backspace gets back to normal mode, but the exclamation mark enters to shell mode. And you generally can use the shell normally here. It's not fully compatible with interactive shell, so you can't do interactive things here. Maybe it will change soon because it's possible and some applications already

## 10:24

Gemini, for example, CLI used to work with interactive mode too, but currently most of the apps doesn't allow it, so it's available only for not interactive. You need to provide all the flags to don't have to enter to the interactive mode. But for example, if you would like to check the status and let your agent know that it's already authenticated, auth status, you can do something like this, and it will print the information about your authentication status to your agent, so your agent will see it in the session history. So you can use it to make some builds or some other things that you want your agent to know about, to don't have to copy paste for example some logs. If you would like to provide some information to your agent, you can just do this here with this exclamation mark. So in this example it could be GitHub auth status.

## 10:25

And if you will start with this bang at the beginning, it will just enter this shell mode. And now I can ask my agent, and my agent will actually know currently that it's authenticated. You can just ask some simple question like this one to check if your agent have access to GitHub currently. And currently we are in manual mode, and this is one of the things I wanted to cover also with you. You can ask the same question inside the VS Code, of course. So we can enter this project, but I will cover the manual mode also, but first, sorry, I forgot that some of you don't have access to GitHub CLI,

## 10:26

GitHub Copilot CLI, so we'll open this project here maybe. I can also show you one more thing maybe first. I will stop here. You can also use this bang, for example, `code .`, yeah, so sometimes if you are working with this agent and you want to see something very fast, you can just use `code .` and it will work the current working directory inside, sorry, Visual Studio Code, yeah, so this is also the way to enter it fast. I usually use it to enter the code in the editor I use for editing, in this case in Visual Studio Code.

## 10:27

And here, when you have this Copilot selected, it also have access to Bash or to PowerShell, so also can prompt it, but the bang will not work here, yeah, so you will have to use the normal terminal if you want, but it's not supported here. But you can ask your agent if it have access to this repository, and if you will inform it about GitHub CLI and will say where to provide this information to don't have to inform it every time. Yeah, and we have to trust this folder first, of course.

## 10:28

Unfortunately many tools are hiding the thinking process and not always everything will be... Okay, this is something wrong on my side. Ah, okay, the memo maybe? Yeah. So this is something maybe I will update. Maybe I will restart, sorry, this is something on my side. Probably it will work for you normally.

## 10:29

Okay, now I see everything, so I thought that I updated it yesterday, okay, okay, sorry. So I will select Sol maybe, or ah, this is simple task, so just for demo we can select Luna, just to make it cheaper, and the correct, yeah. Hopefully it will work now. Okay, now it works. As you see, it was able to use the CLI tool to also get the information about the repository and the pull requests in this example. And you can use any other CLI tool you wish with the agent in the same way, just, you know, Bash.

## 10:30

So this is usually the easiest way to provide access to some tools for agents. We'll cover MCPs of course too, because this is the other way to provide tools for agents, but these CLI tools are also available all the time. I would not do the same thing, but of course it will do the same here. Okay, this will be everything about this first part, where I just wanted you to check if you have access to everything. So hopefully you are already in with the forked project and you have gh authenticated. So I will go to the second part of the course, and then we'll make some exercises also inside the

## 10:31

repository, but now we'll switch a little bit to some basics of AI, because I want you to understand some very important details about how LLMs work and how these agentic tools work generally, because it will help you a lot when you will face some situations where something is wrong, the agent doesn't do what you want it to do. And if you will understand some basic concepts how LLMs work, it will help you a lot to understand what to do and how to help the agent or what to do in specific situation to make it work better, because there are some basic concepts in how these neural networks work that are very important for configuring the agents and to work with them efficiently. So first of all, the agent have some kind of amnesia.

## 10:32

So it doesn't remember anything and it can't remember anything new and it can't learn also anything. So this is one of the important aspects to remember that it have some kind of knowledge cutoff, knowledge cutoff that we'll cover on the next slide. But the amnesia is the first issue we have to handle with agents and we need to remember that they can't learn anything after the training date, and we'll cover it very soon in more detail. And the other thing and the issue we need to face with is the ADHD, some kind of ADHD, so attention disorder, because they have some issues with attention also, so sometimes they can't focus on what is important. They can hyperfocus also sometimes in some specific situations. It's not so that serious that it used to be, so it's

## 10:33

much easier to work with them currently than it was one year or two years ago. This attention disorder was much more severe and annoying one or two years ago. Now it's better, but it still exists, yeah, it's just not... we have tools to help agents to focus better, yeah, and we have techniques that help them focus better on the task. But this attention disorder some kind of still exists, yeah, and we'll cover why and how it works. So we call it sometimes context rot. So the context is rotting, you know, so like a flesh is rotting, the context also is rotting, so the longer the context usually, the bigger the problem. But it's not as big problem as it used to be one year ago, so most of the time even the big context currently works quite fine, but we'll cover it in more detail on the next slide.

## 10:34

Yeah, so it can forget about some instructions and it can hallucinate also because of this. And generally the LLMs are the magic of big numbers. They are some kind of predicting machines, some kind of statistic machines. So they work and think in different way than we do. They work on numbers and really huge numbers and a lot of numbers and a lot of calculations are made then. And there are some mistakes in these calculations also, and we also cover some of them to understand how to prevent these issues. This one we'll skip for now because we don't have enough time, but on the next slide... Ah, sorry, I forgot to send you the presentation. So here is the slide I'm showing currently. So the agent is, the LLM that is powering the

## 10:35

is trained on a lot of data, but this data is frozen in some point of time. Currently the latest models are quite new, so the knowledge cutoff date is around mid 2026. So around GPT models, for example, are like between March and June, depends on the model, but it's around March or June of this year. So it's not that bad, yeah, because it's like three, six months, yeah, so the problem is not huge, but some older models, local models especially, will have this knowledge cutoff in 2025, yeah, so the problem will be bigger. And this is one of the important things you have to remember that they can't learn anything after this date. So they are a little bit like the polar expedition will go in the old times

## 10:36

to the polar, to Antarctica, and they could be very high educated, they have a lot of skills and a lot of knowledge, but they generally don't know anything after the date they started this expedition, yeah, so this is what these agents have the problem with, yeah, they just don't know anything. They are very smart, but after the date of the training, they just don't know anything and we have to provide this data for them. And this is why they hallucinate, not only reason, but one of the reasons why they hallucinate. And there are some models that currently are trained to limit this issue. For example, when you ask some older models what is the current share cost of Nvidia, some older models are

## 10:37

not honest, they will just try to answer the question best as they can. It's not that they want to lie, that they want to manipulate us or something like this, they just predict the next tokens, yeah, this is how they work, yeah. So if they don't have the current information, some of the older models and even sometimes the newer models will just try to predict the best as they can, yeah, so they will provide the information that was true when the training were on the data that they were trained on. So in this case, for example, it could be old share price from last year, for example, because this is the last price they had in their training data. And this is still something that will happen sometimes, yeah, so some models still will be overconfident and they will just predict the answer that is not true right now, but it was true when they were trained on the data.

## 10:38

But most of the models currently are trained to don't provide this type of information. It still may happen, but it's quite rare for the latest models, so most of the models will just say that they don't know and that's the training data just doesn't cover the latest information, so most of the models already know this. But it still can happen that they will not understand this good enough. In this simple question about Nvidia stocks, usually they will know already, most of the newer models will know that they don't know. But if this will be the question about the code, about some methods from .NET, for example, or some other things that are not that obvious, they still can provide the outdated information because they may not be trained

## 10:39

to don't provide this information based on their internal knowledge, yeah, because they have this internal knowledge created on the training data. And sometimes they will just use this internal knowledge, so they will use the knowledge about the outdated version of the framework used, for example. But the way we handle this currently, and most of the tools do this in this way currently, is just that we provide the context, yeah. So if you want the model to know the latest stock price of Nvidia shares, or the latest version of .NET or some, I don't know, C# language or some other things or some dependencies, we just need to provide the context. We need to give model the tools that either model will be able to use actively just by, for example, searching web or using some tool to get stock prices, or for example, documentation to some libraries.

## 10:40

So we will cover, for example, Context7. This is the MCP or some kind of tool for agents that they can get information about latest documentation of anything, any library or anything you work with. So when we provide this context, the better this context is, so the more precise the context we provide is, and the more automated it is, of course, also, the better they will work, yeah. So usually we will try to find the way to provide very precise context for the agents and ideally in automated way, so the agents shouldn't need to do active search, but sometimes it's not possible, so sometimes they will need to use the tool to search.

## 10:41

and we can provide some instructions for them and usually the harnesses or the tools we'll use provide these instructions for them that they should use this tool, for example, when they need the latest information about stocks or latest information about documentation. So this is why the models know about the latest stuff, yeah, that they just have tools to search. And generally how it works is like autocomplete, yeah, so some way similar to autocomplete on the phone. It's not exactly the same, but most of the models still do just autocompletion. It works much more advanced currently with agents, but the internal process is still the same, yeah. They are still based on something what we call autoregression. So they predict next tokens based on the tokens that were provided to them and based on the tokens they predicted before, yeah. So every token that was in the history is used to predict just the next word, yeah.

## 10:42

And it still works in this way currently, but it's just much better than it used to be one or two years ago. There are some diffusion models also for text diffusion, so they don't predict next token, they just try to predict everything at once and they create some kind of noise and they just try to distill this noise. They are denoising like in images, but most of the models, distill models, are used for image generation, but there are some also for text generation, but it doesn't work very well currently, yeah, so most of the models that are on the market, almost all of them are just autoregression models. So they are predicting the next token in the sentence. And this is more or less how it works, yeah, so they just try to predict what is the most probable next token. In this case, it's the word, so it's not token, it's a word.

## 10:43

But just to simplify this, they are predicting the next words in the sentence. And it's still how they work currently, yeah, so they are predicting every next token or character in the sentence, yeah. And this is how they work. And we have some params like temperature or some others to regulate how it works, to regulate so-called creativity, we can call it, but it's generally quite advanced topic, so I will skip it for now, but if you will working with, if you will build the applications, if you will use the models directly, some local models or some models by API, sometimes you will have access to parameters like temperature or some other that can regulate also how model works, so for example if

## 10:44

the most probable next token should be used or maybe it should be allowed to use also some other tokens, yeah, but I will not cover this now, we will not need it for today. And the other thing you need to remember is that they don't see the words at all, yeah, and they see only these numbers, so these numbers are tokens. And for English, it's quite simple because most of the words are just one token. Not all of them, but most of the words are one token. And the program that is converting the words to tokens is called tokenizer. And for GPT models, for example, the latest tokenizer is this one. But every model have its own tokenizer, so it works in this different way for every model, so the other model will generate tokens, just translate these words to tokens in different way.

## 10:45

So I will show on some examples very soon, but this is something that's important to remember that these models are converting text to these numbers and they work on these numbers all the time. And these numbers are generally some points on the huge multi-dimensional map of information, of meanings, and they try to connect the meaning of different words like king and queen and so on, men and women. They use these tokens to predict based on the information they have in the neural network what are the similarities between the words and this is how they work internally. So that's why they use also these tokens. And because they don't see letters, they don't see characters, they don't see words, there are some issues sometimes.

## 10:46

This one was quite a big issue at the beginning, like two years ago or three years ago. So models couldn't calculate how many times the r character is in strawberry. Most of them counted it like two, but correct is three, of course. But it doesn't happen for these words in particular because they were trained, because many people were trying to test these models in this way, so they are just trained what is the correct answer. But in reality they still don't see the strawberry word, yeah, they don't see it, they see these three tokens. In case of this tokenizer, they see, so these three tokens are the tokens that create this strawberry word for this tokenizer, and they see these three numbers, yeah, so they can't calculate this. And if you are sometimes aiming to generate very specific number of characters,

## 10:47

yeah, so you need to remember that they can't count characters. They can't count and they can't create the sentence that will have specific number of characters. For example, when we generate some ads for Google AdSense or some other ads, and we need very specific number of characters for every line, they just can't do this, we need to provide them the tools to do this, yeah, because they can of course use the tool like Python or some other bash tool to count these characters, but they need to use the tool to count these characters because the neural network itself can't count this, it needs to use the tool to do this. And one more very important thing to remember that will also help you when making some decisions is that for English, most of the models have one token per word, yeah. It's not always one token per word,

## 10:48

sometimes it's a little more. So in general, it's 1.13 tokens per word, so almost one, a little more than one, sorry. But for other languages, this is example for Polish, but it's not only for Polish, it's generally for most of other languages except Chinese, yeah, because Chinese is even better than English. Usually in Chinese, one word, this character is one token. But in case of Polish, for example, it's much, much more tokens per word. So we need to remember that they don't see these words, they see tokens and they calculate the limit of the memory, the working memory is also counted in tokens. So when you work in other languages than English, you need to remember that the memory of the agent will be much more limited.

## 10:49

So if you will have some documents or some, if you will prompt in English when agent will respond in English and even worse if agent will start thinking in, sorry, in other language than English, so for example in Polish. So if you will talk and provide documents or some documentation in other languages than English, for example in Polish, it will use much more space in the agent memory, so-called context window, because every word in other languages, like in here in Polish, is two or three tokens. It's almost three tokens for this tokenizer. It's not that bad for some other tokenizers, but for this specific tokenizer, the latest tokenizer from OpenAI, from GPT models, it's almost three, yes, it's 2.6. And it's very similar for other languages also. And here we have very short exercise.

## 10:50

So please enter this slide. And to understand this better and for your specific language, please open this OpenAI tokenizer. This is just an example tokenizer. We have much more of them. If you prefer some other, you will find a lot of them on the internet. But this is on the example of OpenAI GPT models. We don't have currently in this tool the latest for GPT-6, but it's just to understand the basics, yeah, so it's enough in my opinion to use this one, just to understand how it works. So your simple task is to enter this tokenizer and first to use the sentence in English. It could be this one from the slide or some other one, whatever you want. And here we will see the exact number of tokens. And characters, as I said, doesn't matter for agents at all, yeah.

## 10:51

So LLMs doesn't use characters. They don't see these characters. So this is information for us only. This is what they see. And here you can see the exact IDs. So these tokens, real tokens that are calculated by this agent, yeah. So this is what they see, this is what they work with. And for this specific sentence, it's 19 tokens. But you can use, for example, Google Translate or some other tool to translate it to other language. So please translate this sentence you have used here to your language and see the difference in characters for your specific language. For me, for Polish, it will be 19 tokens, 98 characters. But here it's only a little bit more characters, but it's almost two times more tokens, yeah. It's not two times, for this specific tokenizer it wasn't that bad for Polish.

## 10:52

The newer tokenizer is not that good for Polish. It's even worse than here, but it's still much more tokens than it is for English. And you see that you have much more these tokens because most of the words are split in two or three tokens. Yeah, and it will be the same for different languages. Thanks for sending the screenshot, [participant]. Yeah, and this is why if you can prompt and you can talk with your agent all the time in English, it will be much more better for the context window. Of course, our prompts are not a huge part of the context window, but the agent will also respond in the language usually you are using, so it will also respond in your language.

## 10:53

And sometimes it can also switch to thinking in your language, yeah. Most of the models are currently optimized to still think in English. So usually they will still think in English, even if they will talk in Polish or in some other language with you. But sometimes it happens that they switch also the internal thought, the thought tokens to your language that you are using. It still happens sometimes. And then it will be even worse because for most of the work, they think more than they generate, yeah. So it's not always true, but in many cases, the thinking tokens, there are more thinking tokens than the output tokens, the final response tokens. Thank you for sharing. Generally, for most of the languages, it would be like this, yeah, that it would be two or three tokens per word.

## 10:54

But with Chinese, sometimes it is better, yeah. Not always true, but sometimes it's even less than in English in Chinese, yeah. So Chinese is generally well optimized for LLMs. In this case, it's more because you have 21 and for English it's 19, but there are some cases when in Chinese it will be less than English, yeah. But I didn't know that for Cyrillic is less, but yeah, it will be different for different languages. Okay, so this is one of the things I would like you to consider that if you can, please use English for prompting also, it will work better most of the time.

## 10:55

It doesn't matter so much for the intelligence of the model because like two years ago, if the model didn't use English, especially for thought process, you will see huge difference in intelligence, yeah. So the models used to think better in English and if they switch to other languages for the thinking process, you will see the lower quality of the responses. Now, sometimes it's also true, but the difference is really small, yeah. So the intelligence will be more or less the same, whatever language you use. In some cases, it still can be a little better in English, but the problem is really small now for latest models. So the intelligence will be the same, but the number of tokens is still much bigger for other languages than English.

## 10:56

Of course, Chinese models, if you use some Chinese models, are optimized for Chinese even more, so they will work best for Chinese, but English is also very well optimized for them. So it will be also true that if you work with your own language with Chinese models, it's also better to use English most of the time. Okay, so you can try also for Java or for something else. For programming, the majority of the data our agents are reading, read, are code, yeah. So it's not that bad for code, of course. It's the same, yeah, so it doesn't matter because the code is the same, whatever language you use, but the code is less optimized than sentences, yeah. So you will see that there is even more tokens used for code than for normal sentences. Because you will see that you have dots, you have this and so on.

## 10:57

But sometimes, for example, this is one token, not two tokens, yeah. So this could be surprising, yeah. And same with this one. It's one token, not two tokens. So it's also optimized for coding. And even this one is also one token, not two. So, you know, it's not that important, but the important part is that English is usually better than Polish for prompting. Okay, the other thing I want you to understand and to remember to better understand how it works internally and why it sometimes struggle, is that it's not only frozen on the specific date about the information it was trained of, but it doesn't remember just anything. It just can't learn after the training date.

## 10:58

So when you start the session and you say that you are Alex, for example, you will need to repeat this information every time you work with this model because it doesn't remember anything, yeah. The feeling that it remembers something is only because the harness, the program that we use for controlling this agent just provides this information, yeah. So if we provide some information about us, and most of the applications provide the basic information like the username, just by default, we don't even need to do anything, it's just provided. So they know our name because the application provides this name every time when it speaks with the model, yeah, when they send it to the model. And the very important thing that I want you to remember is the agent remembers something only because everything is sent in every request sent to the model, yeah.

## 10:59

So model need to get everything every time when we send it to the model. Model doesn't remember anything even from the conversation we are having in the session, yeah. So in the chat window or in the terminal when we are working on something, the model doesn't know anything about what we did just a second ago, yeah. Everything need to be provided to this model every time. So that's why the context window is growing when you are using the agent longer. So for this example, it's only simple chat, but we have some system prompt always that is always provided. And the first message we send is added to the system prompt and then both are sent to the model. And when we continue the conversation, the agent's reply, we add our reply and all this data is sent to the model every time, yeah.

## 11:00

So this is something what is important to remember that everything needs to be sent to the model every time because model doesn't remember anything. The illusion of memory is only because application handle this and application just provide this memories to the model in automated way. So it's just like clerk that will create some kind of case with files and send it to some expert every time, yeah. And every other message we send is adding more information to this context window. So we have more and more tokens with every message and with every tool the model use, yeah. So every tool model use also make this context window bigger. Okay. We can make a break. We have almost finished. We have only two or three topics to cover here for this theoretical stuff.

## 11:01

So we'll get back to practical exercises very soon, but let's make the break now. Here's the slide where we stopped, and let's make the first break longer as we agreed. So I invite you to the, I don't know, breakfast or some coffee and see you in 30 minutes. So I invite you back at 11:30. Okay, so have a nice breakfast, enjoy your meal and see you soon. Bye. Thanks.

## 11:03

Sorry, but I have some flu or something. Okay, so I have sent a message on the chat about the login. The Entra or the PAT, it probably won't help because based on the research, you just don't have the access granted, yeah. So the ID you saw there, it's the ID of the GitHub Copilot application.

*[Break 11:03-11:31, recording paused]*

## 11:31

And you need to ask your administrator to grant you the access either by directly for user or to add you to the group that you have access to GitHub Copilot CLI. So unfortunately, we won't fix it now. You need to ask your managers based on this research, yeah, but this is something to confirm in your IT department, of course. But this is... Aha, okay, just with GitHub account. Ah, maybe it's your private or something. Okay, but okay, maybe it's just not in... Ah, okay, maybe you have separated, maybe you have separate account for GitHub and it doesn't work with your Entra ID. Okay, so great, thanks a lot, yeah. I'm glad that it worked for you. So it's just not provided in Entra ID. Okay, thank you. So I will try to do this fast because I want to start some other exercises with you.

## 11:32

is with you. But one more thing I want you to understand. So we covered that the context is growing, every message you send, it's adding to the context and generally it's sending everything every time. So this is one more time, something very important to remember, that everything is sent every time to the model. There is some cache, so there are some mechanisms that are optimizing the cost and the speed, but it doesn't change how it works, yeah. It still has to get all the calculations, but the cache, if you heard about the cache, it works in this way, that it's just saved for the data that the model already saw. So for example, for this part, if it was already sent to the model, it's just the calculations for this part of data are just cached. So the model doesn't need to make these calculations again, but it still needs the result of this calculation, yeah. So it still use this result of the calculation to generate the next tokens, yeah.

## 11:33

So it works exactly the same. It's just optimization for the cost and for the speed, yeah, but not for how the model works. So the cache doesn't solve this problem that the models need to see everything all the time, because otherwise it just doesn't remember anything. And here is something which you have built in also in Copilot. There is a command that is called context. Unfortunately, you don't have this nice view inside this graphic user interface, but if you have access to GitHub CLI, if you will use the context command, and you don't need to write full command name, yeah, usually it's enough to write the beginning and hit enter.

## 11:34

You will see similar view for this session, yeah, so this is important that this is for this session. And you can analyze what is inside the session currently, and you see also that the current maximum session size is not the full context window that is available for the model, because most of the models currently have 1 million tokens as a maximum context window size, so maximum size of the memory, so maximum size of the data the model can work with at once. And most of the models currently have 1 million tokens of this maximum size, but it doesn't mean that application will grant you the full size of this window by default all the time. You can change it in the settings if you want, or also for specific sessions.

## 11:35

But currently, as you see, the maximum window is set for 272,000 tokens. So this is the window that is set for this GPT-6 Luna model, and we will need to change this window size if you would like to use more. And most of the application, the harnesses also go in this direction currently. So recently Claude also limited for 400 and Codex limited for 470,000 by default. So more than here, but still not the full context window by default. And one of the reasons is because the attention that I mentioned already, and also the cost, I will cover it very soon. But here when you use this context command with /context, you will find what is inside the session you are working in currently. So you have some elements that are always there.

## 11:36

So like system prompt, custom instructions, that we have some influence on this custom instructions, but system prompt, system tools are always the same, they are provided by the harness. So in this case, the Copilot SDK is the harness. And we have some MCP tools that we also have influence because we install them, we provide them to the agent. And messages is what we are working on. So messages are the real content of the session. So there are our prompts, there are prompts from the agent, sorry, not prompts, the responses from the agents, the thinking tokens also, so the thinking process of the agent, and also the results of the tools or some skills, for example, that were loaded or some other information that were loaded, content of the files and so on. This is all inside messages, and we have free space what is available for this session still. So this is quite new session. We also did one prompt or two prompts here, so there is not much there yet.

## 11:37

And we have something what is called buffer, but I will explain it on my presentation because it's better explained there. You can also see more details here at the bottom, but I will explain it here because it will be easier to explain. And for this 1 million token window, that is maximum for most of the models currently, it's around 750,000 words in English and a little more than half of million words in Polish, or in other languages it will be quite similar, yeah, but you need to calculate it for the specific language, but for most of other languages than English it will be less than for English. So this is the maximum memory of the model, yeah.

## 11:38

So the maximum space it has on the desk, it can work on and see at once, yeah. So it could be all the files, all the messages you send. This is what is maximum data that the model can work with at once and it can see at once. But here is what is inside once again. So this is the same, yeah, very similar to what you had for this context command. So we have the system prompt, system tools. So system prompt is general instruction from the harness, so the instruction from the creator of this harness, so from Copilot, how this model should behave, some safety rules, some general rules how it should behave. The system tools are instructions how to use this harness, how to use the tools provided by this harness, so for example reading files, editing files, making search in internet, using bash commands and so on and so on.

## 11:39

So these tools also have descriptions. And how much tokens it will take depends on the harness, it depends on the specific tool you use. So for Copilot it's usually a little more, but it depends. So here system tools is 12,000 and for system prompt is 11,000, but it depends on the harness you use, yeah. So this is something specific for the harness. Sorry. And MCP tools and skills that we'll cover later, what is it, the skills for the agent that we'll also create one if we have enough time, it also takes some memory. It is generally much more optimized than it used to be. Now I think that I should update this because most of the tools will take less space than here, because maybe you heard that MCP tools, so the tools you provide to the agents are really not well optimized and they take a lot of space in the context window of the agent.

## 11:40

It used to be true, it's still partially true, but most of the harnesses, most of the programs you use are optimized now and they use some kind of lazy loading of the tool descriptions. So similarly as for the skills, they also only provide the basic information what the MCP server is, and doesn't provide the full descriptions of every tool. Because at the beginning, one of the mistakes the creators of this standard and the tools made, it was that they provided full instructions for every tool. And MCP server is a server that provides access to some services, to some tools. It could be, for example, from GitHub also, it could be from Atlassian for Jira, or it could be for Slack or some other services, or for Azure and so on, or for Microsoft 365 platform and so on.

## 11:41

And if you have access to this server, it provides tools internally inside the server. The server just provides tools like endpoints, yeah, it's some kind of endpoints or some kind of functions that your agent can use, sending some parameters to this function. And the mistake they did at the beginning was that they provided all the tools at once with all the descriptions for the tools, so agent had a lot of space taken at the beginning of the session. And some of these MCP servers also made this mistake that they provided like hundreds of tools, yeah, so one MCP server could provide like 600 tools, for example, yeah. It's crazy because for some big platforms it was a lot of tools. And it took a lot of space in the agent memory, yeah, so it was a very bad idea to do this in this way, but now it's optimized, so the MCP servers are much less confusing and much less aggressive in taking the context window, so the memory of the agent.

## 11:42

And skills are also work in the similar way. You don't have full skills loaded, you have only a basic description of the skill, yeah, so agents have only very basic information, what skills agent has access to, and we can also optimize it a little bit. I will talk about this very soon, how to optimize also what we provide to the agent, because as I said before, we should provide the context, and tools and skills are some kind of the context for the agent, in very precise way, yeah. The better, the higher precision, the better we provide these tools, the context, the better the agent will work. So we shouldn't provide tools, for example, that are not needed for the agent for the specific job, yeah, so this is one of the optimizations we'll cover today. And we have memory or instructions. There are multiple types of memory depending on the harness you use, but generally it's some kind of custom instructions for the agents,

## 11:43

and it's also provided at the beginning. And this is this part to here that is always provided to the model, yeah. This is always provided, and we generally start the session with this data loaded at the beginning, yeah. And then we start the messages, we have some reasoning, we have some user prompts, we have some tool calls, some harness notes and some subagents reports, some other agents are reporting to the main agents, we will cover it very soon. So this is growing. And we have this free space and the autocomplete buffer. I will explain it very soon. But generally, as I said, when we work with the agents, it's adding to the context window, yeah, so every message need to be added and everything is sent to the model every time. So it's just filling with the, the longer the session, the more you work in the session, the more data we send every time to the model.

## 11:44

As I said, it's optimized for the cost and for the speed by cache, but it works in the same way. The model needs all this data all the time to predict next token, so to predict the response, next response or the next tool it will use. And as you can imagine, at some point it will be full because this context window is limited and now it's even less than 1 million tokens. And that's why we have this autocompact buffer, because when we get to the end of the maximum memory of the agent, this agent needs a space to make autocompact, so the summary of the session. So what is here, it generally use this space to analyze everything what was done here. So when it was working here, it used a lot of tools, it gets a lot of information from multiple files, from some research, from internet and so on.

## 11:45

Many of these data are not needed anymore, so when you get to the maximum context window, it just summarizes this information to the short summary. And maybe you've heard that it's the moment where you should start the new session because after the summary the agent doesn't work very well and the session is just useless after this. And it used to be true like two years ago, maybe even one year ago, the summarization was bad and it really hurt the performance, yeah. The agent was generally immediately stupid, yeah. It was forgetting things, it couldn't remember what was the main goal of the session sometimes. We made some corrections during the session and it forgot about these corrections, and it used to be true like one year ago, but currently in most of cases, this summary works quite well.

## 11:46

And the other change they did is that on top of the summary, the agents still have the full session history, because most of the harnesses, most of the tools just save these sessions in some kind of files or some kind of database. It could be local database in Codex, for example, use SQLite, but generally it has access to the full session history if it needs to. So this is why it also works better because first the summary is better than it used to be, so the summarization process can differentiate what is important better than it used to. So usually, of course, it's still the compression, the huge compression of the data, so it will only summarize the most important information without all the details, but usually it do this in quite a good way currently, so it's not that it's unusable after the summarization. And because agent have access to this file where the session is, the full session is stored.

## 11:47

It can always also get to the full data of this session if it needs to. Sometimes it may forget that it can have access to this, so sometimes if you see some issues, you can just ask it to see the full session history, to search the full session history. It's enough that you will know that it's available to the agent, so agent can do this. And generally all the agents currently have some kind of access to this session files. So you should remember that you can ask your agent to search in the files for the full session history if you see that it forgot something. But generally it's still not perfect, of course, so sometimes you will notice that there will be some issues. So this is why I will recommend you very soon to use some command like `/rewind`, for example, because

## 11:48

There was some effect that was called the pink elephant effect that, you know, like you ask somebody to don't think about pink elephant and immediately many people just imagine automatically the pink elephant. And it used to work a little bit similar for the models that if you said to don't do something, sometimes at the beginning, like this problem was like two or three years ago, that sometimes there was some good practice to create positive prompts, yeah. So instead of saying what not to do, there was an advice to say what agents should do, yeah. So provide the positive prompt, providing the workflow or the guidelines what agents should do differently, not saying what agents shouldn't do, because when you use these negative prompts, like saying what not to do, sometimes it will work like this pink elephant, yeah. But this is the past.

## 11:49

Now the problem is almost totally gone, but it still can happen in some ways because there are some mechanism that are called attention mechanism. And generally, it's not that all information in the context window, where the context window is full, like for example, close to this 1 million tokens, it's not that all the information in the context window have the same importance for the model. There are some mechanisms that are called attention mechanisms that are helping model to decide what is important, what is not important in this huge context window. And the bigger the context window, the more issues you will see with this attention mechanisms. And sometimes when you will have, for example, some correction, so the model was generating some responses, it made some mistake, for example, here or here,

## 11:50

and you provided some prompt to correct it, that you want it to work in different way, or you provided some information what the model did wrong, and it stopped generating the new version for some time, but sometimes you will notice that it's starting to make the same mistake again because of these attention models, sorry, attention mechanism. Sometimes the information about the mistake, for example, was quite long because it generated a lot of files, it was working for some time, and you just provided one prompt correcting it, and then it started to do it in different way, but sometimes this instruction where you make this correction will be small, very small comparing to the whole context window, and your instruction what not to do or what to do differently will have lower attention, lower importance for the model, yeah. So general good practice is when you notice that agents did something wrong to instead of correcting it, if you can, of course, not always it will be possible,

## 11:51

but sometimes it's better to just edit the previous message, your message, for example, yeah. So in this graphic interface, you can just click and you can just edit this message, for example, providing some new guidance or correcting. Maybe you did some mistake in your prompt, maybe you have noticed that agent did something wrong, and you can here provide the better way to do something, yeah, or guide it how it should do this to avoid this mistake instead of correcting it here, yeah, because if you correct it here, it will still have the history. Here is very short, yeah, but sometimes it will work for some time and it will have the history of the mistake it did, the model did. And in the long session, it can also after the summarization, so when the session was compacted, sometimes your instruction to don't do something will not have the same importance and it will just be ignored by mistake, yeah, but it still happens sometimes.

## 11:52

So if you can, sometimes it won't be very feasible because agent will generate a lot of code and you want to keep this code, but only some small part of this code was a mistake. So you will still want to correct it. But if you can, usually it's better to think if I can just get back and provide some instructions what not to do or what to do differently. And if you can, it will usually be safer in the long time when you will work in this session because there will be no risk that the mistake the agent did will influence the history of this session, yeah, what we will do in the future. And in the CLI you have something what is called `/rewind`. And generally this is the equivalent of clicking the edit in the GUI.

## 11:53

So this is something to remember and what I recommend as a good practice. It's not always possible, but whenever you can, it's usually will be a better idea. And it's the same as editing. And when you hit this `/rewind`, you will see the option to... now we have only this one prompt, but it will generally let me go back to this prompt. For example, here I didn't finish it, so I can rewind to it instead of asking it again to do the same. I don't need this history that it failed or that I interrupted this operation.

## 11:54

I can just rewind and I can just click enter here. And now we have only option to rewind the conversation. If agent will create some kind of checkpoint, it will save the files that were edited, we'll also have this option to rewind the files, so to undo the changes to the files. But in this case, I only have the conversation, so I can do rewind here. And what we did after this is gone, and I have this prompt again, I can do some corrections here if I want, if model did some mistake, for example, or if I see that something didn't work. And I can just hit enter again. And now I will see these messages that agent is asking me again in manual mode for allowance.

## 11:55

But generally it works in this way that you can edit and it can work again without having the history of some mistake, for example. So this is something that I will... It's not always necessary, but generally it's a good habit, I think, yeah. I generally do this whenever I can instead of correcting models in the next message. And the other thing which is important is that some information in the middle will be lost. So currently models are very good in retrieval, so in finding information in the context. Most of the models, even with this maximum context window, have the percentage of the data that are still available and visible for the model is like 98% or something like this. But we need to remember that still few percent of the information in this big context window will be lost, yeah, so it will not see them, it will just have troubles to find this information.

## 11:56

So the problem is much lower than it used to be because, for example, maybe you heard that Google had these Gemini models that were the first to have this 1 million token window size, but they didn't provide the information that the percent, the retrieval rate, the percent of the information this model was able to find in this context window, big context window. So when you did some search of needle of the hay test, so searching for some information in this big context window, the percentage of success was around 60 something percent, 60, 70%, yeah. So imagine that 70, sorry, 50% or more than 50% of the information you have in the session was totally lost, yeah. For example, it could be your code or it could be your instructions.

*[Correction added after the session: these figures mix two tests. In Google's Gemini 1.5 Pro report (February 2024), the first 1M-token model found a single hidden fact ("needle") in more than 99.7% of cases at 1M tokens. The 60-70% figure comes from a much harder test, finding 100 needles at once: about 70% recall up to 128K tokens and over 60% at 1M, so roughly a third of the facts were missed, not half. Newest models on OpenAI's 8-needle MRCR v2 test: GPT-6 Astra 96.3% at 512K-1M tokens (GPT-5.6 Sol 73.8%); Claude Opus 4.6 76% at 1M (the Opus 5.5 system card publishes no such number). Sources: https://arxiv.org/abs/2403.05530, https://openai.com/index/gpt-6-astra/, https://www.anthropic.com/news/claude-opus-4-6]*

## 11:57

It could be some important documents, some legal documents, some agreements, some contracts and so on. So it was really huge problem then. Now it's much lower problem because it's only few percent, but it's still something to remember that in this big context window, there are still some information that will not be, the model will not be able to find them. Still 1 to 3% are lost. And also even if it's not lost, the importance of the information in this big context window is not the same. So this is one of the reasons why they currently don't use the full context window by default, because the lower the context window, the lower the problem is also. And it's also cheaper, yeah, and faster, yeah, so we should use this maximum context window only when we really need to. So for example, when we analyze whole repository, then probably we need the full context window,

## 11:58

but when we work on some feature that is only touching some parts of our application, probably we will not need the full context window in this case. Yeah, and this is the command we already covered, so you already checked it, I hope. It works the best in Claude Code, but Codex doesn't have this command, for example, but Copilot does, so we can use it. But you don't have this view in graphical user interface in the same way. But if you would like to analyze any session, I will soon provide you the skill that I created for you that you can use to analyze any session in much more detail than you have here for this command, yeah, so because everything is in these files, as I mentioned before,

## 11:59

everything is saved. After the compaction, okay, it's gone, but after the compaction, everything is saved in these files with the full session history. And you can access these files anytime. You can also use some other tools to analyze the data that are inside the context window or inside previous sessions. So I have a skill that will provide you more information than this `/context` command, but I will cover it soon when we get to the skills. Okay, maybe it's too much detail, so generally it calculate the probability and the words, but okay, maybe this is interesting that to understand why the bigger the context window, the more probability of the mistake by the model, because models generally have to calculate the similarities and every connections in the full context window,

## 12:00

and for 50 tokens, it's over 1,000 possible connections, yeah, between this information in this context window. Of course, it's optimized and it's not always doing all the calculations, but generally the more tokens in the context window, the more possible connections between these words, and it's generally trying to connect these words in the context window to predict the next tokens. So imagine how many connections we will have for 1 million tokens, yeah, if for 50 tokens only, we have so many possible connections, yeah. That's why these models need huge GPUs, huge servers, and they use a lot of compute because they do a lot of calculations. And from practical point of view, you should remember that usually it's best to put the most important information at the beginning. So it's good to use some kind of spec-driven development.

## 12:01

We'll cover this today. Spec-driven development is generally a method where you start with providing all the information you need for the agent to work. You generally create some kind of documentation for the model. It could be... the form will be different for different companies, we can call it in different way. It could be some kind of plan, it could be some kind of product requirements documents or some architecture decision records and so on. But generally we try to get all the information needed for the model at the beginning and we provide it at the beginning of the session, because what is at the beginning of the session is most important, so it's good idea to think before we do, yeah, and analyze everything at the beginning, and then sometimes we start a new session with the plan, and this plan should provide everything for the model, so the model have everything what is important at the beginning of the session, because what is at the beginning is usually more important than what is in the middle.

## 12:02

**Trainer:** usually more important than what is in the middle. Ah, okay, I forgot to say this about this attention model, attention mechanics, that's this what is at the beginning. At the beginning we have this system prompt, system tools, MCP tools, skills. So this is what is always provided. And even after the compaction, please, I forgot to mention this, please let's see that this is always provided, yeah, so it's not compacted. The compaction only is done for the messages, yeah, so for the history of the session. All the other tools or MCPs or skills or memory files are still provided in full. So this is how we can preserve some information in memory, CLAUDE, or skills and MCP tools, yeah, so it will not be lost. What is lost is the information from the messages, so what we do in the session.

## 12:03

**Trainer:** And also the other thing what I said, because this is most important and some of our first messages are usually most important because they provide the information what we started to work with the agent at the beginning, so this is usually the main goal of the session is at the beginning. And at the end, of course, we have what agent did and what we did very recently, so it's also important. And what is in the middle usually is less important. So that's why usually what is in the middle, we say that it's lost in the middle, yeah. This is one of the issues with the models that the risk of to lost some information in the middle is higher than at the beginning or in the end. Of course, this attention mechanics, so ability to focus or to differentiate what's important or not, is much more complicated, it's much more advanced than this, but this is more or less how it works in very simplified way.

## 12:04

**Trainer:** Okay.

**Participant:** I have a question.

**Trainer:** Yes, yes, please.

**Participant:** So we're assuming this, each time when we asking, making a query, the query is sending together with all the stuff to model, and like if we have one query, the first query cost 10 tokens, and next query will cost 10 tokens plus another query, is correct?

**Trainer:** Generally yes, but the price is fortunately much lower, because if you will check the prices for the tokens the model already saw, so the tokens that are in cache, because when the model works, so I will show it here again.

## 12:05

**Trainer:** When model works, it adds the messages, it adds all the results from the tools, our prompts, the responses from the model, and it all start to be input, yeah, because the output is all added on the top. It could be our prompt, but our prompt is also input for the model, and the responses from the tools are also input from the model, so it's added to the input. So the only output of the model is the response of the model and the thinking tokens of the model, but generally as output of the model. So it generates this thinking tokens and then it starts generating the final response, but it's connected.

## 12:06

**Trainer:** The application separates this, but in reality, the model is just in the one process of thinking and then providing the response. And yes, it's always added, so it's growing. And every time we send it the next message, it's bigger and bigger. But fortunately for the cost, it's not that simple because we have this cache. So everything what model already saw, if it didn't change, so if it's the same, we didn't change something in settings, because if we change the model, for example, from one model to, I don't know, from Opus to Sonnet or to GPT, then the cache is invalidated. It's just gone, yeah. So it need to create this cache again. But it only sent it once and then other message that is sent to the model, it could be from the tool response or from our prompt, is already cached, yeah. So the first message after the cache invalidation will be cached again and the next messages will be cached again. But generally everything what model respond,

## 12:07

**Trainer:** the input is also added to this history and everything is added to this history. And because the cache price is much, much lower, the problem is not that big because we pay like 5 or 10% of the normal cost of input tokens. If we will go to the Visual Studio Code and you will select the models, and you will select for any model this button here, we'll see that we have cache read and cache write in the price of the, sorry, the credits, yeah, the credits you have in GitHub Copilot. And you see that input is most expensive, no sorry, sorry, output is most expensive, 50, this is very cheap model, yeah, but it's 50 credits for million output tokens, so what model generates.

## 12:08

**Trainer:** So the thinking and the response of the model, it could be also the function the model want to use, yeah. It's not always the response that is sent directly to us. It could be the function model use, some tool model use also. It's also the output of the model. And this is most expensive as a price for the million. But in reality, this is not the biggest cost we pay. This is counterintuitive, but the biggest amount on the bill is the cache. The cache is the lower price for the million, but we send it all the time as we talked. We send everything all the time and this is mostly from the cache. So cache ratio, so the percent of the data we send that are from cache is usually 90 something percent, 97, 99. It should be close to 99, yeah, this is the goal. And so 99% or 97% of everything we send to the model is from cache.

## 12:09

**Trainer:** So we pay for this much lower price because in this case it's one credit only for Luna. But this is the huge amount of data, yeah, so that's why the cache is the higher position on the bill, yeah. When you see the analysis of the sessions, you will see that usually the most tokens go, or the credits, sorry, go for the price of the cache. Okay, have I...

**Participant:** So in theory, cache will be not available, or we will disable cache, I don't know if it's possible, but if cache will disappear, then each time we will have situation when we need to send our query and this query will cost the same price plus new query.

**Trainer:** Yes, there's something like cache write, so if the cache will be invalidated, because cache currently

## 12:10

**Trainer:** for most of the tools, it's one hour the expiration time of the cache. After every time we send it, yes, so every time we talk with the model, the model gets some input. It could be from some tools, it's not that we have to prompt, yeah. Every tool we use, every tool the agent use is sending input to the model, yeah, the response of the tool. So every time it starts the counter for the expiration date for the cache again. So if agent is working all the time, generally this cache will be always fresh, yeah, and it will use this cache all the time. But if, usually it's one hour long. So if you will have break longer than one hour, so you will not work or agent will stop working and you will not prompt again, and you go from the break, for example, or start working at the beginning of the new day on the morning,

## 12:11

**Trainer:** then you pay for the first message you sent, you pay the normal cache write price to write to the cache again. And then after this, the full history of the session is cached again for the model, yeah. So the history of this session is from the files on your system or in the cloud, depending where you have this session. But this history is just in some kind of persistent memory like files or database. And when we start working with the model again, when the cache is invalidated, so when it's gone, generally after one hour, like in the morning when we start working, but we continue work in the previous session that already has the history. And we start here in the morning. When we first send this, when we send first message here, our input, our user prompt, everything will be sent to the model and we'll pay once only the cache write.

## 12:12

**Trainer:** So this price will be paid once only. And every other time it will be already from cache. So we'll pay the amount for cache read, yeah, so it will be much cheaper. But if we will make another break or if we change the model, for example, from one to, from Opus to, I don't know, GPT Sol, then the cache will be also invalidated. And again, we will have to pay the cache write for the first message we send, and then it will be cached and again we'll pay the cache read, not cache write, yeah, so this cache write is only once when we start a new session or for the new data it see for the first time also.

**Participant:** So per session we have a new cache, yes?

**Trainer:** Yes, yes, and if you change session, yes, it will be new cache also, yeah, so.

**Participant:** Can we share this cache between sessions?

**Trainer:** For Copilot?

## 12:13

**Trainer:** Probably not. I haven't heard about this. They are working on this in Codex. So Codex currently, they changed it like one month ago that they said that cache is forever. I hate this word because it's always a lie, because nothing is forever, especially the cache. But they changed the policy that they don't invalidate the cache, yeah. So for the subscription users, the cache is without the invalidation date, so it will not expire for some long time. So even if you will start the new session in a few weeks, it will still work if you are in the same session. But they are working also to share this cache between sessions, yeah. So if in new session you will have some data that will be similar, I'm not sure if it works now, but there is the goal also for them to optimize it, to also use this cache between the sessions if some data are the same data, yeah.

## 12:14

**Trainer:** But as far as I know, for Copilot, it doesn't work yet. But this is something I will write to my question list also, and I will check.

**Participant:** Okay, if I may, I have just a quick question, but the cache doesn't help us with context windows, just with cost optimization, yes? Because it doesn't...

**Trainer:** Yes.

**Participant:** ...cache itself doesn't like make...

**Trainer:** Yes, yes, yes, yes, yes, yes. No, no. The model still needs all this information. It just don't have to calculate it by using all the parameters, so it doesn't do all the calculations. It have the calculations for the data it saw already in the cache, and it just get this data from the cache. So the result of these calculations of these neural networks are taken from the cache and then it only calculates what is new, yeah. So it needs to make all these calculations inside this neural network for the new information that was provided.

## 12:15

**Trainer:** The old information is just taken from the cache, but it's still there, yeah. So it still needs all this information, all the results of the calculations to generate the next tokens, yeah. So when it generates the next token, next response for our prompt, for example, it still needs everything from this session to generate this response. It just doesn't need to do all the calculations again, it just takes them from the cache. Okay. Is it clear more or less currently or?

**Participant:** Yeah, but another one last question.

**Trainer:** Yes, yes, sure. No, no, sure.

**Participant:** So to reduce cost, the best solution will be if we start from making a big query and after that only precise this query, or we should start making query... I mean,

## 12:16

**Participant:** the first query should be the biggest query, yes? More precise regarding the topic.

**Trainer:** I'm not saying that always, but generally in some kinds, yes. Generally when we use this methodology or the, sorry, spec-driven development approach, we usually try to provide all the information at once to the model at the beginning and to provide everything what model needs at the beginning. And to optimize costs, it's more, the cost optimization is more when we delegate to smaller models. So we will cover this very soon when we delegate to subagents, and the main agent we work with is like Opus, only the orchestrator, and it doesn't do the work and especially it doesn't read, because reading as I said is

## 12:17

look on the price, on the how many credits you pay for input or for cache read. But in reality it's much more expensive because model is reading much, much more than writing. So the output is more expensive as a price for the million tokens, but it works with like hundreds of times more input tokens than output tokens. So the input is most important and this is what we should focus on when we want to optimize the cost. So what is input heavy? Research in internet, research in files, generally analyzing everything, analyzing some data, analyzing some, I don't know, video or some images, some screenshots, making, for example, tests when agents need to get logs or analyzing logs or analyzing the results of tests and so on. This is reading, yeah, and this is very input heavy.

## 12:18

And we should optimize this mostly. We don't need to optimize the output so much because usually we want the best model to generate the code, yeah, so we want the code to be high quality. But usually we can also delegate it to some other subagent. But generally what is most important for the cost optimization is to delegate research to some small models that are much cheaper like Luna or Haiku. They are good enough to make research, but we need very good instructions for the main agent that we'll work with, and we'll cover this very soon, yeah, because we'll talk about orchestration and about the most popular model of working with agents now, so some call it master-slave relation, yeah, that we have main agent, our orchestrator, that it's some kind of manager, and we have workers that are only doing exact the work that was delegated from the main agent.

## 12:19

And they could use smaller models like Luna or Haiku because most of the time the decisions should be made by the smart model. And the code could be written also by the smart model, but all the heavy input work like research, reading files, analyzing or checking tests or some logs or so on could be done by smaller models. And this is something what we'll cover, and this is most important for cost optimization. But the other part is quite important also in this spec-driven development. Usually the idea is that we should start with providing all the information with back and forth talking, the discussion with the model to make sure that it has everything what it needs to do the task. So every information, every tool it needs to do the task we want the model to do.

## 12:20

And then if we start the automated process, if this model could work for many hours, I have sometimes sessions that have even few days, you know, like 72 hours, for example, the model is still working. And if you work in this way, the cache will never invalidate also, yeah, because it will always be fresh, yeah. So it's also some kind of cost optimization when you let agents work in autonomous way, because if you prompt it manually, you will just have these breaks sometimes, yeah, especially if you work with many sessions, many models. But now this problem is not that big because one hour is usually enough, yeah, for us people to make some decisions and to provide the feedback. But like half a year ago, six months ago more or less, the default was five minutes only, yeah, so the cache was only five minutes, yeah. Now it's one hour for most of the providers, so it's much better. So one hour is enough for us, but when it was five minutes, it usually was not enough for us to make some decision, yeah, so the cache was invalidating much often,

## 12:21

much more often. I will also...

**Participant:** [inaudible]

**Trainer:** I will check this also to confirm after the second break. Okay, I will cover the cost optimization very soon because we will talk about delegating and we will talk about different models that we can use for the job, yeah. So to choose the right model for the job, and this will also help with the optimization. Okay, this was already covered. Yeah.

## 12:22

Another way to optimize is to start the new sessions for the new topic. Of course, it will start the new cache, but the number of data we'll have in this session will be much lower. So if we have new topic, usually it's cheaper to just start new session instead of continuing the previous session if it's not necessary. So if data from this session is not necessary to the next thing you want to do, usually it's just better to start the new session. It will be cheaper and it will also help with attention mechanism, yeah. So the model won't have this issue with the attention, with the focus, what is important, what is not important in the session, because you will start with new data. Sometimes it's also possible to create some summary, for example, from the previous session, but usually we can just trigger the compact anytime. So in most of the tools you have also if you would like to

## 12:23

save on tokens, if you just need some summary what was done so far and you don't need to start something that is connected with what you were working on, but the full data is not necessary, you can trigger compact anytime. You have this compact prompt. Oh, this is great, they added this. This is new. Only Claude had these focus instructions previously, but this is great they added this. So I will use it more than before because compact in some tools only lets you trigger this automated compact anytime. So anytime in the session you can trigger the compact, but now, as you see, you have these focus instructions. Sorry, I will make it bigger. So we have these focus instructions here,

## 12:24

and this is something what is not in all tools, but it's great that it's in Copilot now, because you can provide some custom information what you want to focus on when the model does this summarization, yeah. So if you, for example, want to continue only some specific work in this session and most of the things you did are not so important, you can compact this session anytime by providing these custom instructions to let model only focus on specific part of the work or, for example, only what was left to do if you don't need the full history. Then in this way you can also remind the model, for example, about some very important instruction or correction you made, yeah. So for example you can remind the model to make sure that it will not forget that you in this summary to mention that you provide some correction that you don't want the model to do something again.

## 12:25

But we'll say that usually it's better to move it to some user instructions or for some memory files and so on, but we can also do this here. I will send it on the chat. It works also in CLI, of course. So if you would like to, for example, we only need the user information, we can say, for example,

## 12:26

it's just to show how it works, yeah, but you can do something like this and in this way it will create this compaction. It was very fast now because it was very small, short session. But in this way, this compacted version will only have some very basic information we want it to have currently, yeah. Yeah, and this is something what we'll cover, yeah, the more specific we are by providing the context, the better, but we'll cover this soon. Okay, that's important. Okay, I will get faster by some of these

## 12:27

topics because we don't have enough time, but you will find generally everything here. If you will be interested in some more details, you will find much more than I will be able to cover here. Okay, so let's get to the tools. So more practical now. Maybe before I will go further, I just want you to know that in this course repository, you have the folder that is called course materials. And you will find here much, much more than I will be able to cover in one day because I use the same course materials or very similar course materials also for five-day courses when we use much more than we'll be able to do here. So for example, if you will be interested with CI/CD processes, how to use agents in CI/CD processes for some code review or for fixing something or for getting information from, I don't know, Jira, Confluence,

## 12:28

you will find some examples how to do this in any harness. So in Claude, in Codex, in GitHub Actions, GitLab, Jenkins. There is even some PR-Agent that is open-source agent that you can use in any CI/CD process, that is some kind of ready-to-use pre-configuration that you can just configure very easily without much work. But you can generally configure any agent, so for example, Copilot to do any type of work in CI/CD processes because you have this headless mode, yeah. So you have this Copilot CLI that can be used with this -p flag and you can provide any prompt and you can in this way generally automate anything in the CI/CD process. And you will find some examples here.

## 12:29

For example, this is on the Claude Code example, but you will find this type of examples here, that you just use this Claude in this headless mode, you provide this prompt. This is also -p like in Copilot, and you can provide some other flags. This will be different for Copilot, but generally you have this prompt here and you just provide this prompt as an input, for example, and as a prompt and provide the diff from pull request only. This is very simple example, but you will find these kinds of examples in this course materials. So I send the link here. You have also agent configs, example configs for Claude, Codex, Copilot also, with some aliases, for example, or with some customizations of agents, with some custom, for example, here's custom PowerShell

## 12:30

start script if you would like to start agent with some specific rules and with some specific token. You can also do some kind of script like this and start Copilot with some specific rules or with some alias, yeah. You can also provide the token, for example, for Copilot to work with Copilot only with some specific tokens for some specific organization if you have many accounts, for example. And in the same way, you can create alias, for example, for GitHub CLI, so not Copilot CLI, but GitHub CLI, to provide token to this alias, yeah, in the flag if you would like to have multiple aliases for multiple organizations or repositories, for example. And you will find a lot of materials like this also in some research. You have a lot of research on a lot of topics that could be interesting for you.

## 12:31

So I will not cover everything here, but I want you to know that you have a lot of examples and you can ask your agent to just talk about this. You have this course guide that provide everything what is here to the agent, so you provide this one file to the agent and it will know everything what is in this course repository. And you have one very important file for you also, not only for agents, that contains most of the links to the documentation, but also a lot of data from some research, some people to follow. For example, here are the section with people I would recommend to follow after the course, yeah. So just to don't forget that it's here, I want you to know that this is important file.

## 12:32

For example, here is the people I would recommend to follow on YouTube, on Twitter, X, in Polish also. And it's a lot of data here, so I will not cover here this, but I just want you to know that you have it here. Okay, let's go back to the practical stuff now. Yeah, this is something we know probably. I don't use the autocomplete at all almost now. It's quite good in Copilot, but I don't use it because I don't write the code anymore, like for one year almost, or yeah, I think it's around one year currently. I didn't write a lot for more than one year, but the models, the huge jump in quality of code generated by models were around October last year.

## 12:33

So this was the moment where I wrote less and less code and starting from this year, I almost don't write the code at all because it's just much, much slower and just doesn't make sense anymore. And even people who are very AI skeptics and they didn't like the models, most of them currently agree that it doesn't make sense to write code anymore. Even if I remember, Linus Torvalds, creator for Linux, also said that, or even Uncle Bob also said something like this, yeah, that it's probably just something what we will not do in the future at all because it just doesn't make any sense anymore. So we'll need to change our mindset and we will need to focus on organizing the agents, providing the task, be more like managers. If you like it or not, unfortunately, this is the reality we are currently in.

## 12:34

So suggestions and autocomplete will not be very useful anymore because of that. And also the Ask, the chat also is not useful anymore because you don't even have it in most of the tools anymore because generally, whatever chat you start, usually the session is some kind of agent session. We don't use this chat session anymore. It doesn't make sense. And the same is with Plan mode. Most of the tools still have this Plan mode, but this is something which probably will be removed very soon also, not because we shouldn't create plans, because we should, of course, and we still do even more than before. But the Plan mode that is in most of the tools was created before subagents and before the LLMs were smart. And we needed this plan because it was preventing the agents from editing anything. The Plan mode used to work in this way that it was allowing the agent only to read files and not to edit files or not to use some commands or tools.

## 12:35

Currently, it doesn't make sense anymore because usually we want agents when we create the plan, when we create some kind of research, we do some research about tools and so on. We want agent to be proactive and we want agent to have tools and to sometimes edit multiple files because we want sometimes the agent to create some kind of documentation. So usually in this spec-driven development paradigm, we want agents to analyze everything at the beginning and help us make all the decisions and write sometimes multiple files, not only one plan file, but multiple files with some architectural decisions, for example, or some information about the functionality of the application, some test cases, some which usually write few files, not only one file. And this Plan mode also only allow model to create one file with the plan.

## 12:36

And usually it was also forced to specific location and most of the tools forced some internal location that wasn't inside the repository. But I usually also save these plans inside the repository because I do some kind of code review of these plans because, and generally the documentation we create with models, we cover it very soon. And generally we use skills, we'll cover skills very soon, and skills just replace the Plan mode. So there are some plans to remove the Plan mode from the harnesses, but this is not reality yet, but you can expect that it will be removed and replaced just by skills that will be much more flexible. Sorry. And yeah, the most important change is that we work with agents all the time and we work with agent teams or generally orchestrating many agents and we will focus much more on the harness and creating the context window.

## 12:37

So we call it not prompt engineering anymore, but we call it usually the context engineering, because we focus on providing everything to the agent, what the agent needs to work efficiently. So we provide it as a context for the agent. Okay, so we use the Copilot harness. The Local, as I said, will be removed probably in February. The Agents window is a new view and maybe we'll focus on this now. So let's switch currently to VS Code again. And probably some of you are still working in this traditional view that has the files at the center because files used to be most important because we were writing and reading them all the time. So whatever we did in our application, we just had to write it here, we had to edit it and read it all the time. But because the agents are

## 12:38

generating the code and we work more and more with agents, and this code and the files are something that we don't work all the time. We just get to them from time to time where we do code review, where we accept changes, where we want to analyze and understand what agent did. Sometimes we don't even need to write the files. We just ask the agent what he did and to explain us what was done and provide some snippets, for example, or some fragments. That's why this interface is not longer the optimal interface, especially because we work more and more with multiple agents, not only with one agent. Most of the time I work with many agents at once. I use some external tools for this. This is Herdr. So this is the agent manager, but it's an external tool that I can work with on multiple machines, also with multiple agents.

## 12:39

And I have the notifications from them. We will not cover this tool, but I will just send you a link because this is some alternative. And there are a lot of tools like this, some agents managers. And this is the trend generally that you will have a lot of tools that will help you to work with many agents at once. But generally, if you work only with Claude, you don't need some external agent manager because they are great when we work with multiple agents like with Claude, with Copilot, with Codex and so on, with AGI, then you need some kind of agent manager to have one place to rule them all. But when you work only with Copilot, then the Agents window view is probably enough for you. So you can click this button all the time and you will get to the Agents window.

## 12:40

And all these tools are optimized for different workflow. You can now even close... Some time ago it was attached to the main window. So if you close the VS Code, you close also the Agents window, but it also changed and you now can close the VS Code IDE and you can stay in this Agents window. It's still IDE, sorry, it's still VS Code, it still has all the functionalities, but it's just different interface. This interface is just optimized to work with multiple agents because what is most important now is the chat, because this is the place where we spend most of the time. And this is very similar to this view. When we get with this left arrow to the left, you also have this view with sessions. And whatever other tool you will use, for example, here is the Claude, you will also see the sessions on the left.

## 12:41

And you can work with multiple agents at once in this way because you have some notifications from them or the status what they are working on and so on here on the left. And most of the tools look very similar now. So you have the agents on the left, you have some statuses, sometimes you will have also even some interface to just provide the feedback or answer to the agent without even entering the session. So we don't need to go to the session to accept something sometimes. I'm not sure if I like this idea, but yeah, it's possible. And you have some icons or colors, for example, to see what is the status of the agent currently. So if it has some questions or if it's working, if he created some changes in the files and so on. So we have this left panel with chats. We can create some projects even here or split by folders and so on.

## 12:42

We can have some archive with done agents and so on. And this is the second important part. So we used to have files here. But files are, as I said, not as important as they used to be. So now working with multiple agents at once is more important. So we have these sessions of multiple agents at left. And in the center, as I said, we have this main session, the chat where we spend most of the time. That's why it's in the center. And we have the right panel that is most of the time hidden by default because we don't get to the files, we don't get to all the details, to the diff all the time. Usually we need it only from time to time when we want to check something. We don't have to go see it all the time when we work with the agent. So that's why it's hidden on the right.

## 12:43

And this is how people start to work more and more because this is more optimal for working with agents generally because you have what is most important on the left and in the center. And what is less important, at least not as often used, maybe it's still important, of course, but it's not something what we spend most of our time anymore, is just on the right when we need it. So we can see the diff. This is the changes. We can see the files, so we can go to the files as we always could in VS Code. But we also have some other tools that wasn't there before agents. So for example, we have built-in browser. So agent can open the application we are working on or can do some research even if we need. And we have some pull request history and so on. I will not cover everything, but we have terminal also here, but it's also not something what we need all the time.

## 12:44

because most of the commands in the terminal are done by the agents usually. So this is also something that would have changed. So that's why this interface is different and all the tools follow the very similar concepts now. And the other difference is that in this Agents window interface, you don't have the Local agent anymore. You have only these three type of agents. So we have this Copilot SDK, so the main harness we use most of the time, but you have also Claude and Codex harnesses and you don't have this Local, for example. This is another change that you see here. And you also have the ability to easily switch to some cloud sessions,

## 12:45

so we can create cloud environment in GitHub and you can also switch to WSL easily. And you even can switch to SSH sessions on some remote servers, for example, or some virtual machines or on our laptop, for example, or other physical device. That is also easier now because most of the time I currently work on other devices. So the device I'm usually on is only for my interface and I use it as some kind of terminal to work. But it's not where the real work is happening. The real work for me is always happening on some external devices. So that's why we have this SSH, for example. Here it's sometimes much easier to work still with this interface, but we can use the session from another computer using this SSH connection or just load cloud session on GitHub Cloud if you want to, if you can of course, because maybe your organization will not allow this, but this is also the option we will cover a little bit.

## 12:46

And one more word maybe about this Ubuntu, this is generally the more optimal way to work with agents because agents edit a lot of files and they copy a lot of files and they start installing a lot of dependencies and make builds many times in the same time. So if you work with multiple agents, they will make builds or install some dependencies in the same time. So you want something more optimal than Windows. And that's why usually the WSL, the Windows Subsystem for Linux, will be just much faster for file operations. So if you can, if you have WSL, I recommend to start working with agents in WSL. It could be Ubuntu, usually it will be Ubuntu.

## 12:47

And agents not only works a little better in Bash, but it's not that important because like one year ago agents had troubles with working in PowerShell, but now they're quite good in PowerShell, so it's not a big issue anymore. But still the file system is much faster on WSL. So all the operations on files, if you work inside the WSL, so if you don't need to work between Windows and WSL, but if your agent is all the time inside WSL and all the files are inside WSL, it will be much faster. So this is one of the recommendations also that I would like you to try. But if you can't, if for some reason you work with some projects that require just full Windows environment, I just want you to try Windows Dev Drive.

## 12:48

This is something which is not Linux anymore, but it's also faster file system for Windows 11 that is recommended for development, and it was always better even when we used to work manually, but now if you will work with multiple agents, it will be much faster for them because they do much more operations on files and much faster they do this, they need much faster file system to work than we used to have, used to need, because we are much slower, yeah, and agents are much faster. So to don't slow them down, it's good to provide them the fastest possible environment.

## 12:49

This is the link just for your consideration. This is like new partition, yeah, you create a partition and you just put the development files in this partition and you work with agents in this partition. It will be just much faster. But if you can, of course, this is WSL and we'll cover other topics later. And you can choose the folder anytime and open new folder or work in your repository directly. If you have repositories on GitHub, it's also very easy to just start a new work from any repo, also remote repo. Or you can, if you have it already cloned, you can just select any folder here because this view is not attached as normal VS Code IDE was to one project, yeah. In this Agent view, you can work, Agents window, you can work with multiple agents in multiple projects at once, yeah.

## 12:50

So every session could be from different project. And this is very important change also that I would like you to remember that you can easily work with multiple agents in multiple sessions currently. And other thing, if you can, if you have available the Claude and Codex, I recommend you to test this Claude. Codex maybe not that more, but I would recommend to test Claude. So if you can, if you have it available, and from the previous group I know that you had, so probably you also have, please try it and download it. This is important to understand that when you choose this harness, you will use

## 12:51

almost the same code that is controlling the agent as you would use the Claude Code CLI. And also the files, the configuration files will not be used from GitHub. So if you have some instructions, if you have some copilot instructions, we'll cover it soon, it won't be used, it will use the Claude settings. So you will have very similar experience as you would work with Claude directly, but just in different environment. And it's also important that you will still use your credits from Copilot, yeah, so you will not need to have a separate subscription for Claude. You just use the same credits with Claude or with Codex, but you use the Claude harness which is, in my opinion, still a little better than Copilot in some ways. For example, the auto mode that we'll cover now is much better, in my opinion, in Claude.

## 12:52

And you will also have different commands here because here we have the commands from Claude, not from the Codex, but it's not that you will have everything what is in Claude Code CLI, but maybe not most of them, but some of them will be available here. But this is the limitation that in Claude Code, if you will work directly, you will have full access to Claude's SDK, to all the options. And in this interface, some of them won't be available, unfortunately. But one of the biggest benefits, in my opinion, is the auto mode that is currently better than the Assisted permissions mode that you have here in Copilot. Because Assisted permissions will ask for your permission much more often than auto mode.

## 12:53

And this is what I want to cover now because I'm still waiting here because we are in this manual mode and maybe you are still using it if you are using the manual mode. So what we have for Copilot here, so manual permissions. I want you to immediately stop doing this because maybe you are different, but if you are like 99% of people, so the research is quite clear that it's very dangerous mode because it provides you illusion that you are in some control of what agent is doing. But the data from research are very straight and very clear that most of the people, like 99% of the people stop reading or if they read, they don't read it with full understanding what is going under. Because first of all, the commands are longer and longer and more advanced. This one is very simple, yeah, so this is something that I can read, yeah.

## 12:54

Just gh repo view and name of owner. But first of all, it takes my time. So I have to analyze this. And I have to spend my time to accept everything. And the research is clear that most of the people just start sooner or later mechanically click yes, yes, yes. And this is of course very bad because you just don't have any real control. You just allow everything without reading. And even if you read the descriptions, because sometimes these commands are much more advanced, sometimes the agent is using something which is called code mode. So it doesn't write command directly, it writes a script and it just runs the script. It could be Python script, it could be PowerShell script or some other script. But it even doesn't show you anymore everything what is happening inside. You will have to get inside the script and read the script.

## 12:55

And nobody does, yeah, because it will take a lot of time. So we don't do this and it's very dangerous mode currently, this manual mode, because almost nobody reads or understands what is happening there anymore. It's too complicated. The commands sometimes are like many, many lines. The files they generate in this code mode are like thousands of lines sometimes even. Maybe not often, but usually some hundred lines, for example, and you will have to read it all the time to understand what it's doing. So in reality, when you use this manual mode, you could just switch to YOLO mode, yeah, because it will be the same, yeah, so allow everything. And at least you will not lie to yourself that you are in some control. Because when you switch to allow all, at least you understand that you don't have control, yeah.

## 12:56

But in this mode, most of the people, maybe you are different, but most of the people just stop reading this or even if they try, they just can't concentrate, they can't focus and they stop understanding what they are reading sooner or later. So that's why these Assisted permissions, sorry, if you change to it, usually it will show you this information, ah, okay, now it's gone. But it will show you this information, how it works. But if you hover, just hover, you will have this tooltip also that it's just LLM judge. They call it judge. So this is some kind of agent that is making these decisions for you. So it can make mistakes, but let's be honest, we also can make mistakes. But first of all, it will really read every tool, every command that the agent wants to execute. So we at least have some agent that will do this in reality, not only pretend that it's doing this.

## 12:57

So this is one of the reasons why I recommend to switch to Assisted permissions immediately. Unfortunately, currently for Codex, as far as I know, it's still using some quota, so some of your credits. But if it didn't change yet, it probably will change soon because other tools are currently using so-called decision models. So they don't use LLMs anymore. This one uses LLM still. So that's why it could use some quota. But it's still worth it because it will save a lot of your time because you don't have to click all the time, you know, the permissions or yes, yes, yes. Or it's much less dangerous than allow all, especially on your normal computer where you shouldn't use this allow all in my opinion at all. It's okay in automations, in some CI/CD processes or in some separated

## 12:58

environment like in some dedicated virtual machine for agents, then okay, you can take this risk and use this allow all to make it even more automated because it will not ask you at all. Because these Assisted permissions, it's not that it will not ask you at all. It will ask, it will elevate to the human, to us from time to time, but not for every command, for every tool, for everything what agents want to do. Only when this judge will have some doubts, if it will not allow the agent to take some action, then it will elevate to us to let us decide. So it will still ask us, but much less often than in this manual mode. And unfortunately, it doesn't work very well yet. So it's elevating to you, to user, much more often than I would like to.

## 12:59

So it's not dangerous at all in my opinion. It's usually blocking more than I would like it to block. And that's why I recommend to check Claude because Claude has a little different approach here. It also works in very similar way. It also uses the judge, so there is also a model, an agent that is making this decision. But first of all, they allow the model to make some mistake and to correct itself before they will escalate to the user. So usually it's like that up to five times the model will be just corrected: sorry, you can't do this, try another way. It could provide some feedback how it should behave in different way, why it's dangerous. And the model can try again using different methods. So it will not escalate to you as often.

## 13:00

This is the first important change. And when you use the, I'm not sure if it works for Copilot, probably not, but when you use Claude directly, they also don't use the LLM, they use decision model. So it's much smaller, much simpler, and on Claude subscriptions, and it's the same on Codex subscriptions, it's free of charge, yeah, so they don't charge for this auto mode at all. But in Copilot, they will probably charge a little bit for this too, unfortunately. But this is something that I also add to the research and I will try to add to the questions because I'm not sure about this. If I will get some answers, I will update also the course materials because I usually add some update section here if I have some new information for you.

## 13:01

So I will try to give you some update here with these questions I had, if I will not manage to find the answer now in the break, during the break. Okay, maybe we'll make the break and we'll cover and we'll start the exercises here after the break and we'll cover also the worktrees and so on. Yeah, okay, so let's make a break for 15 minutes as we agreed, so let's get back at 1:15, 15 minutes past 1 p.m.

## 13:02

Okay, so have a nice break and see you in 15 minutes. Or maybe 17.

*[Break 13:02-13:18, recording paused]*

## 13:18

Okay, [participant].

I mentioned the code mode, so I sent you a link where you can read more about this because this is one of the biggest changes that happened this year also. We'll cover skills soon, so this is the second huge change that happened this year, but you have also this code mode

and algorithmic programming generally, that is huge trend in this year. Because most of the... maybe not all harnesses handle this yet very well, but the trend is that agents more often, instead of using tools directly... So when you use that, the agent is just calling the tools one after the other in some sessions, so they just use the tool like check GitHub, check the help, as I said. They know that this help exists, so they are also learned and triggers in this direction to use this help for the documentation if they are not sure how something works. And then it just make another tool call, this is bash tool, so it just can terminal tool, shell tool, there are different names, but generally use some command in the terminal.

## 13:19

And it could be very simple like this one, it could be some more advanced like this one. But this is generally the old way the agents used to work, and they still do in some cases, in some simple cases it's still the default way. But for more advanced work, you will notice that more often they will generate the code, some scripts and they will execute the script. And the same thing happens also when you work with some code migration, for example, if you want to understand the whole codebase or if you want the agent to migrate from one version of the framework to the other, more and more often you will notice that they will generate some kind of codemod. Not code mode, codemod. I'm not sure how to pronounce it, sorry.

## 13:20

But this is just a script that modified the... so this is from modification, yeah, so it modified the code in algorithmic way. And this is the approach, the way the agents are working more often, that they just generate the code instead of making direct calls. So they can just generate one file and then just trigger this file to do some more complicated work instead of calling, I don't know, 10 or 100 tools one by the other. So it is much slower to work in this way. This is much faster. And for algorithmic programming, for some migrations or for analyzing huge repositories, this algorithmic programming, code modifications or some scripts that will analyze huge amount of code are much, much faster, yeah. So this is the trend that's happening in our harnesses.

## 13:21

So this is one of the reasons why this manual mode just will not work at all for you in many cases because it will be just too complicated to understand what is happening inside. So now of course I can do yes, yes, yes, but we should just skip it and you should use this permissions command also. Here in CLI you have this permissions command and you can also switch to Assisted permissions here. Okay.

## 13:22

And one more thing about the harness and this Assisted permissions and Autopilot, maybe because I didn't cover Autopilot and Codex sandboxes. We don't have enough time to go very deep in the details, but you have some custom instructions also for this Assisted permissions mode. And when you see sometimes in this manual mode, maybe you have noticed that sometimes it will ask to add to allow list some commands for the future, that it will not ask for this command in the future. This is something that still works for this Assisted permissions, so it will overwrite the defaults. So if you will add some commands to allowed commands or denied commands in configuration files, it will also override these Assisted permissions. It will just either always allow or always deny some commands. So it still works.

## 13:23

So we could configure it manual mode, but we can also just get to the configuration files and ask our agent to do this. I don't do this manually anymore also. So this is something what is in JSON files for Visual Studio Code and also GitHub Copilot CLI stored inside the files. So you can add, for example, this assisted approval instructions to customize also how it works a little more. So here we'll find some more details, but we don't have enough time to cover it in all the details, but you can read more about these permissions and how it works here. Yeah, this is something what we already covered that you can rewind. It's called also undo, but you can also just click in the chat and edit your previous prompt.

## 13:24

Here in CLI you need to use this `/rewind`. Here in chat you just click the previous prompt and you can edit it or escape will cancel. Yeah, this is something that we'll cover very soon, or no, we already talked about this, yeah, so the plan mode and headless mode. Okay, so yeah, this was something that I also covered. You have some examples here for this non-interactive mode. Okay, so maybe we'll go to the instructions now. This is the first way to personalize your agent because we don't want to provide all the information all the time, of course. We have multiple ways to do this.

## 13:25

One of the ways is this GitHub `copilot-instructions` file that is possible to add in two places. One is in your user folder, and this is where we can still use it because it doesn't make much sense to use it anymore inside the repository. I will tell you why very short. But if you will go to your user folder and you will find the Copilot, you can find this `copilot-instructions.md` file here. And this is the place where you can still use it, but the `AGENTS.md` file that we'll cover now also works there. So, sorry. So you can add some instructions that were very specific to Copilot, for example, or something which is very generic for all the projects you work in.

## 13:26

So in this user folder, when you provide this in the user folder, not in the project, these are the instructions that will work for every agent everywhere where you are working with this Copilot agent. So wherever you work, it will just be provided to the agent. Let me send you path. So here are the user-level instructions. And if you don't have them already, I want you to think what type of instructions you can provide here. Usually, it will be something very generic. It should be something that will be important for every session you work with every project.

## 13:27

Generally, whenever you work with Copilot, this is something what will be provided to every Copilot session. So you shouldn't provide here too much details about specific projects or specific technologies. It should be very generic only. Usually it will be something how you want the agent to work. If you want it to stay very... to generate very brief responses, to don't be verbose and so on. Or if you want it to generate more, I don't know, bullet points and respond with step-by-step instructions, for example, and so on. You can add some instructions like this here. So whatever is important for you every time when you work with this agent, but also some information about you. So for example, what type of programming you do usually, what is your specialization or what are your preferred tools or

## 13:28

you shouldn't be very specific here because this will be used for every agent every time. But if you have some instructions that you want the agent to remember every time you talk with this agent in every project, this is the place where you can add it for Copilot only. And this is also very important that this instruction will work only for Copilot. So if you work with other agents, it will not be read by them. This instruction will be only used by Copilot, but Copilot also reads the `AGENTS.md` file. This specific one is also in my Copilot folder, so it will also work only for Copilot. This one was added by one of the tools that we'll cover today, the Context7 for documentation. So it was added automatically and both these files are read by Copilot, so it will read both of them.

## 13:29

So it's just a matter of your preference currently. But these `AGENTS.md` files are more generic currently because you can add them also to your projects on different places and these files will be read by other agents too. Almost all the popular agents currently read this `AGENTS.md` file. While this one will be very specific to your... only for GitHub Copilot, this one will be used by any agents you work with. So here are more details. So next to these instructions, we can have the instructions also in our repository. So I will go to the files here in our repo. And you will notice that we have these instructions also here in `AGENTS.md`.

## 13:30

And this file is for the project. But this standard is read by almost all popular agents currently, yeah. So maybe not 100% all, but most of the popular agents read this `AGENTS.md` file. So if you keep your instructions here, this time of the project level, it will be used for any agents in the future if you will switch to other agents or if you will use also, it's very important, this... sorry, now we are in the Copilot harness, but if you will start new session and if you will choose Claude or Codex here, that instructions are also read by Claude or Codex. Claude harness used to read only `CLAUDE.md` in the past, so we still have it here,

## 13:31

but it's not true anymore. Currently, Claude also reads the `AGENTS.md` file. We used to add some kind of import here, so this is the `@`, because we are importing the content of the `AGENTS.md` file here. It still works, but it's not necessary anymore. So you may find sometimes in the project something like this, but it's not necessary anymore. Currently, you can just directly add all the instructions in this one file and Claude and Copilot will read these instructions from here. And you will have... one of the topics to understand also is that these instructions could be added on multiple levels. So here we have the root instructions for the whole repository, for this project. And we should cover very generic, important information for this specific project that will be used by every agent every time when this agent work in this project.

## 13:32

And it shouldn't be very specific because if you will provide information about specific parts of the application, it will be just not necessary noise for agents that are not working on the part of the application you are providing the information about. So for example, if you will provide very detailed information about backend, how to work with backend .NET code, for example here, and you will work sometimes with frontend parts with Angular, for example, it will not be necessary for that agent to know all these details. So you shouldn't provide these details here. It's not the right place for these instructions. If you need to provide these details to your agent, you can nest the AGENTS.md files inside your application. So whatever part of your application you are working on, you can create, for example, for web, you can create, for example, the file here.

## 13:33

So you can add new file and you can add AGENTS.md file here and you can add specific instructions for web app only, for example, and you can just write them below. And this instruction will be read by any agents that will start working inside this folder. So while this main file is read by every agent every time when they are working in this repository, so it should be generic because of that, this one will be read when these agents will start editing or writing or reading files inside this folder. And it will be, and this is important, this

## 13:34

instructions will be added automatically to the agent. So agent doesn't need to load these instructions in some manual way. It will be just provided automatically by the application, by the harness. So Copilot will just provide this information. And important that we don't need to do anything manually, agent don't need to do anything manually. And this is the main difference between these instructions and skills that we'll cover very soon because skills are loaded on demand. So only on specific situations when we want to use some instructions from the skill or the agent want to use some skill to do some specific work, but we'll cover this very soon. But these instructions are added automatically, so we should provide here information that will be needed by the agent that is working in this specific folder every time for every agent that is working in this folder. So it also should be quite generic.

## 13:35

It shouldn't be instruction that is needed only in specific situations because for instructions for specific workflows or specific situations, for example, for best practices when writing tests, we can or doing tests or running the tests or, I don't know, mocking, for example, we can provide these instructions or some instructions about web performance or SEO optimization or accessibility optimization. These type of instructions should go to skills because skills are the instructions that are used only for specific situations, specific workflows like optimization of SEO, optimization of accessibility, for example. But here we should provide instructions that will be generic and will be needed by this agent every time when this agent work in this folder.

## 13:36

So it should be also very, very short. Usually the good practice is to don't add this instruction at all at the beginning. So we shouldn't add just in case instructions that maybe it will be helpful. We should add instructions here when we see the problem. So if you will notice some problem that is concerning this specific folder only and code that is in this web application folder, for example, you should ask yourself if every agent working in this folder need this correction, will need this instruction to correct this mistake the agent is making every time when we work in this folder. If yes, this is the correct place to place this instruction. If not, if only in specific situations, the skill probably will be better. And if the instruction we are, if we have noticed some problem that is that every agent will work inside this application have,

## 13:37

so it's not only for web, probably this main root AGENTS.md will be the best place to put this instruction in because it will be read by all the agents every time. And you can try in your own projects or now we have this one, but you can try to enter just to see how it works. You can, we'll see if it works, yeah. There is some type of cd command if you would like to change the current working directory and you can select, for example, app only here. This is the way how you can change the working directory for the agent you are working with currently. So we have changed to the app and now the main application is in the app folder and this is the place where we have the instruction from and this is the main folder the agent is working on currently.

## 13:38

So this is something that is sometimes useful in the CLI. And if you would like to generate the instructions, you can check it, but this is something that I don't recommend, but I want to show you why. And there is some command that is called /init. You can also suppress it if you don't want agent to suggest that it can generate the AGENTS.md instructions, but you can generally add this /init, use this /init command and you can also add some more instructions here so you can customize it a little bit.

## 13:39

But I don't want to, I will not use it normally, I will show you that it works, so if you want you can use this /init command and generally what this does, it generates the instructions for agents based on the information it can get from the repository. But it will find only obvious information, so this is the problem with this command and that's why it's not something what is recommended anymore. Now it works a little better, but it's still not very well optimized inside Copilot. So some other harnesses like Claude do this a little better now, but it's still not something what I would recommend there because this command can't do things that are the most important things in the, can't put the most important instructions to the AGENTS.md file because it just can't find these instructions inside the repository. Because how this command works is that it will just start the agent that will analyze the repository and it will just scan the most important files, some mcp.json, some other files, some, I don't know, pom or some package.json files and so on.

## 13:40

And it will make some scan. It won't be very, very detailed, so you will see that it will not take like one hour to analyze everything. It will just do some few minutes scan, so it will be quite shallow, not very, very good research. And it will find everything what is quite easy to find only, yeah, so it will not find details that are the most important. And it doesn't have any way to understand what is not obvious here, yeah, because it will put obvious things and it can make mistakes also, because if something is not obvious, it cannot understand very well what is inside some folder, for example, or why we use some specific convention, how the application works. So you can try this command, but usually what is added by this command here is something what shouldn't be there.

## 13:41

It's not always true, of course, sometimes it will work well, sometimes it will work not very well, but it will never add the most important instructions because it will only describe what is inside the repository. And this is quite easy for agents to find, yeah, because if this agent can do this right now in like two minutes or three minutes, any agent any time can do this and can generate, for example, tree of the folders or get to the package.json file, for example, and see what are the dependencies of the project. And these are the information that shouldn't be put here. For example, the same with versions of frameworks, we can put some very generic information like the top main version and some very generic information about the stack that we use .NET and Angular, but we shouldn't provide detailed information with specific versions, for example, because it will be outdated very soon,

## 13:42

so in just a few weeks maybe, it will be outdated information if we provide too much details here. And this is the mistake that was made by most of the agents, these harnesses, these applications like one year ago. When they created these AGENTS.md files and this /init command, it was generating very big files and usually it described all the application in one file in the root because at the beginning only this one file was supported. It wasn't possible to nest the files inside the folders. And it described what was quite obvious, and it wasn't able to describe what was not intuitive. For example, in my application, in this repository, you have course materials folder. Of course, you will not have this folder in your normal repositories, but I bet you may have some other folders that are not very intuitive. And my agent will have really big troubles to understand using this /init command what is there, it could be hard for the agent.

## 13:43

And it will not know, for example, that I don't want the agent to read the files from this folder at all, yeah, because it's only for you and it just shouldn't read this folder at all until I ask the agent, yeah. Of course, this is very specific for this course materials, for this repository, but you will have similar examples in your repositories that something will be there that will be very unintuitive for the agent and it will not figure out itself how it should handle this folder or some other instructions. So that's why this file should be usually write by hand by you or with agent, but not with this /init command. And the other thing that is most important here is the workflow and the rules you want the agent to follow every time for every agent that is working inside this repository.

## 13:44

You can put some generic workflow and rules here. And this is something what the /init command will not find at all because it's impossible. It just can't get into your head or into your some other procedures or some, I don't know, some documentation where you describe your workflow, for example, or some programming standards in your company. You will have to provide this information, then yes, it will be able to add it, but usually it's better also to create this manually and I don't spend much time writing code anymore, but I spend quite a lot of time to create these rules and create these workflows. Because usually I either edit them manually and write them manually or ask the agent to write them, but then I correct them and optimize them manually usually also because these instructions are most important part of the harness, yeah, because they will guide the agent how you want this agent to work in this repository and what process this agent should follow. And I will cover this workflow now, but

## 13:45

I just want to check, yeah, it's asking me some questions yet. Yeah, sometimes you will get these question forms. It could be also in the terminal and in the graphic interface. We'll cover it very soon, but yeah, I would just tell it to leave it as is. Yeah, it's asking us if you want to add something more. For now, not. I just wanted to see what was created here. And if we have these Assisted permissions, as you see, we have these Assisted permissions approved.

## 13:46

So the agent was providing answers or making decisions instead of me to approve some tools, some other agent, the judge. And the problem with these /init commands is also that by default all these commands will create the default file for the specific harness used. So in this example it created the GitHub copilot-instructions.md file, not the generic AGENTS.md file, so it will work only for GitHub. And I personally work with multiple agents, so I want the instructions that will be more generic, not only for one specific agent only, so I prefer to use these AGENTS.md files because of that. So it added these instructions here.

## 13:47

**Trainer:** Now we had some instructions from my main file because I see that it still was working in the main folder. The switching of the folder didn't completely block the access to the AGENTS.md file I have, so it was using my AGENTS.md instructions, so I see that it's much more close to what I would like here to be. But usually if you will use it inside your normal projects, these instructions will be more generic, it will just not have the information, very specific information for the project. But for example, this information sometimes is not necessary on this level because this is on the global level. Sometimes you want it on the more specific level because not every agent needs to know what is inside, for example, when agent is only doing some tests,

## 13:48

sometimes it doesn't need to know what is inside the application in specific folders, inside source for example. This is of course your decision. Sometimes you want to provide this information, but this one I will for example provide deeper and I will add it more inside the folder where we, so for example in app folder or in source folder, because we can add something like this here. And for this specific part, I personally would prefer to add it probably not here, but here, but this is of course something to figure out for you to optimize, but you need to think what specific details are needed for the agents in which folders. And the question is also if they really need this instruction here, because if the names are intuitive,

## 13:49

we just don't need to explain what is inside there, we need to explain only what is not intuitive if something is not aligned with the standards. Because most of the agents, at the start of the conversation, they get the structure of the folders, they get in the system instructions. When they start the session, they get general the structure of the main folders with some tree of the folders, so they usually already know what is inside, what the folders are, yeah. So if these names are quite intuitive, we just don't need to explain it to them at all. Of course, it's your decisions, it's just what is the good practice to don't add too many things. And you should especially avoid adding here instructions that are something that could be outdated, that could be not true in like one month, for example, yeah. Because if you put something here that will be outdated in one month, it will not help agent at all. It will only make the agents work harder, it will just confuse the agent.

## 13:50

So if you will, for example, provide some very specific versions of frameworks. But currently, most of the agents won't do this anymore, yeah, because this was the mistake that they did like one year ago. But currently, as you see, they didn't provide this type of details. Here they provide, for example, PowerShell 5.1. I'm not sure if this is necessary because maybe I work with multiple agents with multiple types of command, maybe some of my agents or some people in the project work in WSL, the other work in PowerShell. So not sure if we need this at all. This is another thing to consider. I see that I have some problem with the connection too. Do you hear me?

## 13:51

Okay, so this is something only with this remote. Okay, I've sent you the file. And this workflow is not something that everybody will follow for sure. This is just an example, but I want to share with you some best practices that are already quite common. It's not that 100% true for every project, but usually they will be something that you should consider at least. So, for example, if you follow this spec-driven development methodology or this approach, and you provide to the agents some kind of documentation or some kind of decisions, the more you provide at the beginning of the session, the better.

## 13:52

You will have some kind of documentation inside your repository, or it could be in some Confluence or some other place, but you need to explain to agents how it can get to these files if it's not in the folders. Because in my example, it's inside the folders, we have docs, and we have these PRDs, ADRs, so product requirements documents, architecture decision records, some design system, for example, and so on. And we ask agents to read this if they implement new features or refactoring some existing functionality. So we need them to use these files all the time because they should describe the functionality, they should describe the technical decisions and so on. So this is one of the things that is good to consider. The other one, for example, this is also maybe not necessary all the time, but the best way for agents to work is usually to start with, if they use CLI tools, they should use the help,

## 13:53

instead of making a search inside internet, I will explain why very soon. If they are using the other type of libraries, I provide the Context7 tool for agents to search inside the documentation or inside the repositories, and we will cover it now, because the web search, the default methods the agents use, is very expensive, it used a lot of tokens and it's very slow, because when the agents just make normal search, it will first get some information from the internet from the internal search tool, and then it will have to read the websites that were provided, and usually it will have to read full websites or it will get a lot of information that

## 13:54

are usually not the best information, not the information we really need. So there will be a lot of garbage, a lot of noise in these results. And that's why usually it's a good practice that they should use this web search as the last resort, and we should provide them some better way. In this example, it will be Context7 as another tool that they can search in documentation that will provide much more precise instructions, much more precise results about some libraries, for example, or this help also will provide much better results for specific tools, and usually it will be enough. They don't need to search in internet. The other thing that is worth considering for your agents is test-driven development. So the approach where from extreme programming where you start with tests and then you add the code.

## 13:55

So you start with failing tests, then you add the implementation and you go to green. So this is the red-green approach. And it was always quite hard for developers to work with this in this way. It was possible to addict from this approach, so some people really love it, but it's at the beginning is very, very challenging and you need to force yourself to work in this way. But for agents, it's the opposite, yeah. They write tests very easily and they love to write them. I would say that they like to do this a little much too, they write too many tests and this is the other problem we will fight with, because they usually duplicate unnecessary tests and they write too many of them, and because of this, tests are too slow sometimes. So this is something we will optimize, but they don't have this problem that people have, that they don't like to write this test at the beginning.

## 13:56

And this test-driven development provides the same benefit as it does for normal human developers. It forces agents to think first about the edge cases and about the functionality, what should be implemented, how. And agents just need to think about this first before it starts implementing the code to handle all the... it just forces the agent to plan what agent will do before it starts implementing the code, yeah. So it's quite good to test it. In my opinion, you should try to work in this way with your agent. The problem I mentioned is that they write too many of these tests, but it's quite hard to optimize this on this stage. What I do, I generally do reviews or some maintenance once a month, for example.

## 13:57

I ask my agents, it could be automated, so you can just schedule some automated work and just trigger the agent to create a pull request. And you can just optimize this test once a month, for example, to remove duplicates, to remove tests that are testing the same thing in two or three or five or even ten, sometimes, different ways, but without providing much value, because this is the problem that is quite common with agents, that they produce too many tests generally. But the other problem is that they produce flaky tests or they produce tests that generally have false positives. So the test is green, everything seems to be fine, but in reality the application doesn't work. And this is the only really good approach to fight with this problem, because your agent can write automated tests as we do.

## 13:58

So it can write scripts with unit tests, with integration tests, with end-to-end tests. But even when it writes the end-to-end tests, if it will be automated test as a script, the risk that it will pass but application won't work is really high. It's quite common for agents to make these mistakes that they will not notice something, that they write the test that is passing, but the application doesn't work at all. And the only approach that is almost 100% secure for this to fight with this problem is to let agents do manual tests on the top of automated tests. From our perspective, of course, it will be also automated test because we will not write it, we will not run this test, but we can simulate how manual tester work and agent can just use some tool. It could be, for example, Playwright CLI.

## 13:59

It could be making manual requests to API to some endpoints, but not with automated scripts that it will write, I don't know, like long script to do all the request. It should use it in manual way, one request by the other. And the best way, of course, will be if there is some interface to just let agent use this interface that will use the endpoints internally by the application itself. And if there is some user interface, usually Playwright CLI will be the best tool to work with to do this manual test. It's not the only one, but this is one that I recommend. And in this way, when the agent will use Playwright CLI or some other tool similar to this, because there are many similar tools, it will not write scripts,

## 14:00

it will use tools, one tool after the other tool, like open the website, click this button, go to, I don't know, scroll down or make a screenshot, check the screenshot manually and see if everything is fine on the screenshot, and so on and so on. So we force the agents to use, by using this tool, to make manual tests like we will do this manual test and also to make screenshots. Of course, it will be very slow and very expensive, yeah. So this is the problem with these tests, but this is the only way that it's really almost 100% accurate and it will prevent the false positives, it will prevent the passing tests generally that are that application fail, but tests pass, because agents almost always find that the application doesn't work at all when it's just clicking it manually. Maybe not all the time. We can plan this step only after some phases, for example, but

## 14:01

if you will work with your agent in this way, that it will use some tool, it could be Playwright CLI, it could be, for example, Playwright CLI, it could be Chrome DevTools CLI or MCP, because it also have the form of MCP server, but usually CLI will be better here. Generally for local tools, CLIs are usually better, but we'll cover it very soon in more detail. So if you let your agent do this manual test, it will usually work better and less risky. And also to don't mock anything for end-to-end tests. Usually we should just use real stack, some real database, it should be, of course, some staging database or some local database, but it should be real stack. It also will prevent flaky tests or some tests that are just doesn't provide real information

## 14:02

and just will pass, but application fail. So this one also is important. And for mocking, usually it's good to instruct the agents to first manually use some endpoint, for example, and check the real response and the real object that we need to send as a payload to the endpoint and use it instead of using documentation. And of course it shouldn't use its internal knowledge because this is the problem that if agent will try to use this internal knowledge from the LLM, there is a high risk that it will use the outdated, it will mock based on outdated objects or data structures. Okay, I will cover this later. Yes, [participant], sorry.

## 14:03

**Participant:** Yes, so I could ask, so how do you in this whole flow see a role of a human? Because what you described really seems to be like testing, writing tests and verifying tests is done only by agent in your approach or in this approach. So how do you verify like [inaudible]? I think not only me, how do you say I'm happy with, because fine, agent got some information, right? So it's like internally consistent with the code it wrote. I guess because it is, it verified it passes, but how do you see, but leave aside like a UI, because most, some people... how do you...

## 14:04

**Trainer:** This depends, of course, on the project and how important or how risky is the code you generate. I work sometimes with clients that are from sectors like finance, for example, with banks or with sectors that are building, for example, some infrastructure for machines, for example, for refineries or some things that can generally, you know, blow up, it can just, you know, explode, or if you will write something that is for, I don't know, airplane autopilot, of course, then I think that we should do as much manual work as we need, as possible. But most of the code

## 14:05

It depends of what we are building, okay? If you are building some internal tools or some tools that are not used by millions of users, usually you can totally automate this and we don't need to go very deeply and I make this final step with just my final approval on the very end. So I not only let agents to do this whole process automatically, I let them even commit everything, then now we have this instruction that it shouldn't commit, it shouldn't push. But in some projects, I let them create the pull requests without me doing anything manually. So it's not only write the full application, it tests everything automatically, it check everything if everything works, it makes screenshots and analyze these screenshots, compare them with designs, for example, and so on. But it even can create a pull request and it can even go one step further.

## 14:06

It analyze the CI/CD results from some linters, for some other tests that are done on the server side on the CI/CD process, and it gets some response from code review agents that are also, sorry, configured on the repository. It could be in Jenkins, it could be in anything what you use, it could be in Azure DevOps also, in some pipelines, in some workflows. And it get this feedback from that agent, it could be added to Jira, it could be added to Bitbucket, to anything, wherever you work. And it can even implement and decide if the agent that was providing the feedback is right or not. So I have this flow also for some applications that the agent is making decision if the suggestion from the other code review agent is right or not. And it can implement or not based, of course, on the research or checking in the reality in the code if the code review agent was right or not.

## 14:07

And then I go to check this final step, even sometimes with deployed application on the staging, for example, or some dev server. So sometimes in some cases, I even let them even deploy to some staging server and also make some tests on the staging server if everything works. And I ask them to add, for example, some video because it's also possible that agent where is doing this manual test, it can record screen. It's very, very simple for agent. It could just record screen. It not only can make these screenshots that I described here, but you can go even one step further and it can record everything what it's doing. And in the end it can... I have the skill for this that this video usually is very long because agents are slow, but I have the skill that remove every frame that is like, you know, nothing is happening for some time because agent is thinking.

## 14:08

I have the skill that agents just remove these waiting periods and then I have like one, two minutes video with full flow implemented and I can also watch this video and see the screens. And for some type of works, in my opinion, it's totally fine because if you create good tests and if you have this workflow really optimized, it's usually just working fine. So the code will be, if you have good instructions, if you have this workflow optimized and these instructions for agent optimized and the skills are also teaching agents, provides the best practices for how you want the agents to work and write the code. Usually this code will be very similar to what you will write currently. I'm not saying that it's easy to do just like, you know, in one hour or one day. It usually requires some

## 14:09

some optimization. It will take days or weeks to optimize it. But when you will optimize it, usually I just can approve at the end or provide some feedback with ready to use application on some staging with some pull requests with video and so on. But of course, it depends on the project. There are some projects that are much more complicated and it will not work fully. The more complicated the application, the more you use, I don't know, some microservices and so on, the harder it will be to create the full flow. So to do what I explained, what I described here, we call it sometimes the software factory. This is the term that is used for this whole process when you automate everything and you can just provide the specification at the beginning. So we use this spec-driven development to provide and optimize this specification at the beginning.

## 14:10

Then you have some kind of black box or dark factory, some call it dark factory because it's fully automated, then like in real automated factories, the lights are off when the machines are working because they don't need the global lights. They need only some little light for cameras, for example. And that's why they call it dark factories. And we just focus on the final stage. So we need to have some very well optimized process to validate the quality of the results. So make some performance tests, make some security tests, make some code review, automated code review, manual code review, get these videos, get these screenshots and so on, some staging and so on. So this last step is very important of course, but what is in the middle, usually not everywhere of course, but in many cases could be fully automated, that we can focus only on the first stage,

## 14:11

so when we provide everything to the agent to let it work autonomously and to have all the decisions and all the information it needs. And then on the last stage where we need to, of course, validate if everything is fine. But I know that it will not work for everyone and for every project. It will be harder for some projects, it will be easier for other projects. But this is the trend generally, that more and more companies try to get to this stage that it will be some kind of software factory, because it's just much cheaper and much faster. But in some other... and I try to work in this way everywhere almost when I can. If it's possible, I try to automate it as much as I can because it's just much simpler and much faster. I can deliver much more

## 14:12

tickets, much more work done in simpler, in faster way. And I can work on multiple tasks in the same time. So I can delegate and focus only on the beginning of this process when we create these PRDs, ADRs and documentation, create the plan. Then we start this automated work with all these rules: the test-driven development, the manual quality assurance, then with some validation and with some rules for subagents and so on. We'll cover this soon, and then some completion criteria and code review rules, for example. And then in the end, I try to get to the point that I don't need to do much during the process of code generation. But this is me. This is something that works very well for smaller companies, for some simple applications, for some startups.

## 14:13

In big companies, in enterprise level, especially for some finance, for example, companies, it won't be that easy, of course. This is something where the industry is heading right now. So everybody tries to get there because it's just much cheaper and much faster. But in case of, just to get back to your question, in application where it won't be possible to automate full this process, I usually try to let agents to generate some bigger chunk of work. So for example, you can even notice it when you analyze how we split the work. Usually, maybe not full epic, but multiple tickets could be done at once.

## 14:14

So we don't need to split these tickets in Jira, for example, in so many small tasks because agents can do many tasks at once. And you can just split them for the humans in bigger chunks. And then we do a plan. So we create a plan for agents that go inside the details for the implementation of the whole functionality. Usually when you add some new functionality, you can just generate this functionality at once. If you can access, of course, to backend and frontend, if you work with both sides of the application or even some data and so on. But this is something what also is changing because there are some research already and data that we will need more generalists and less experts. Because in most of the teams, the Scrum teams were consisting from some experts that were specialized in some areas.

## 14:15

And we see that Scrum team sometimes will be one person with agents, with some experts that are not the part of the team all the time. So they are only helping when they are needed because they are not needed all the time as they used to be. So the one person could be an orchestrator or manager or tech lead who is speeding the work, checking this work. And this person will be more generalist than it used to be so it can cover full stack application with agents. And then we don't need to, we can split this work in less tickets. So the whole feature, for example, could be one ticket, not five or ten tickets, like it used to be in the past. This is the direction. I'm not saying that it's

## 14:16

easy like this in one day or even one week. It could take a lot of weeks or even months to get there, but this is something that is possible in most of organizations because even big organizations do this right now. So either Microsoft, Google, everybody is heading in the same direction. Everybody is optimizing this to create some kind of software factory. Because it just works. It just works now. It's just possible. It's not easy, but it's possible. And yeah, I'll try to cover this now because I have some skills and sorry, I did it too theoretical so far. So maybe do some more practical things. Yeah, we go to the skills. So I will close this one and we'll go to the exercises because we don't have much time.

## 14:17

Time. Yeah, so I want to cover this workflow now. We covered the instructions a little bit. We cover the workflow, but not the spec-driven development yet. And I want to explain how this spec-driven development can work. And you have multiple frameworks also. And we'll install some skills for them. And I will also send you some links to the spec-driven development workflows. But we'll not focus on them now because first of all, there are a lot of them. And I don't recommend using them in most of cases, to be honest, because the problem with all these frameworks is that they are not optimized for your specific application, yeah.

## 14:18

Sorry, it's not this one. They will provide some framework that will work for some people and could be used as some example how it could work. But in my opinion, sooner or later, you should optimize it and create some version of the workflow for your organization, for your project, for your company. Because using these frameworks is a little bit outdated way of thinking about software engineering because now with agents it's much easier to customize everything and there is huge trends even to get rid of dependencies, yeah. So many people just get rid of dependencies because it's much easier to create your own optimized version of the dependency because agent can easily create maybe not huge frameworks like .NET of course, yeah, but some smaller libraries.

## 14:19

It doesn't make sense to use some external libraries in many cases because agents will just create much more optimized version of this library for you just in few minutes sometimes. So this is one of the trends and because of this, how easy it is to generate code, how easy it is to generate some workflows, also some documentation and so on, I think that it's also better to create your own version of this spec-driven development with skills, without using the frameworks you can find. But of course, you should understand how they work to understand why they made some decisions. But the problem with all these frameworks will be that it will be quite generic and it won't be optimized for your specific situation. So I use and I recommend to create your own version of skills that will help you create some kind of spec-driven development workflow.

## 14:20

And I have some skills for you provided in my repository. So for example, I have a skill to generate product requirements document and it will guide agent how to write this document. And I want to cover what is skill now also because skills are really simple concepts. They made a huge difference how agents works and how we work with agents this year, because they're really something what revolutionized the approach to agents this year. But the concept is really, really simple. The only thing that the skill has to provide is one file, is this SKILL.md file. And some skills are only this one file and nothing more, yeah, so some are really short. Because this is the only thing that is necessary to have a skill.

## 14:21

So the name of the folder is the name of the skill. And there you have the only one necessary file that is skill markdown. And skill have this name one more time here. And the only thing is the description or the trigger. Some people say that it should be called trigger, not the description. Because we shouldn't describe what this skill does, we should describe when the agent should use this skill. So in which situations the agent should load these instructions. Because as I said, the skills are different from AGENTS.md files because AGENTS.md files are loaded automatically by the application, by the harness. So generic instructions that should be always used when agent is inside some repository or inside some specific folder should be added to these AGENTS.md files.

## 14:22

But instructions that are used only for specific situations like creating product requirements document, making code review, responding code review, making, I don't know, some SEO optimization, for example, or some other things or some performance optimization or so on, so on. These are workflows that are very specific to the situation. So they should not be added, this instruction should not be added to AGENTS.md files or some other instructions for agents. These things should be added to skills because agent can either, agent can use this skill when it finds in this situation. So for example, if we ask agent to write a PRD, it will have the information that it has this skill to write product requirements document and it can decide itself to use this skill. Or if agent have some problem inside the application, we can provide some skill that will help this agent to handle this specific type of problems.

## 14:23

And if the agent see that it has the skill that is specialized in this specific type of problems, it can load it when it needed. And the other way to use the skills is manual way. So we can just use the name of the skill to trigger the skill anytime we want. So if we want, well I have it provided from, we won't have it now because I have it in my repository, but if we have some skills configured for the agent, we just start like this write PRD or write ADR or some other skills that are provided. I have the skills installed globally, so that's why I have them. You won't have them yet. I will install the skills soon. But you can also just use the command and use any skill that you have already created.

## 14:24

And there are some built-in skills also like code review. Usually, most of the harnesses will provide some skill for code review, and this is the command that is nothing more than a skill that instructs the agent how it should do the code review, for example. And you can create your own skill for this also. You don't need to use this built-in commands. You can customize it by creating your own skill. And the other thing that is, of course, necessary in the skill is the instruction itself, yeah. So this will be usually some kind of workflow. It could be also some knowledge for the agent, so some information that agent needs, but usually it will be some kind of workflow, yeah. So what agent should do step by step with very specific instructions, what should be done with some rules. For example, here to create this product requirements document,

## 14:25

we can force agent to always ask questions, that it's necessary to ask minimum five questions every time. And we can provide some example information that the agent should get to write the PRD and should make sure that it has all this information. And we can provide some rules and some templates. For example, for this document we can provide the template. And most of the skills are quite simple, like this one file, but they could have some other files like references, for example. So in this case, I have different workflows for different situations for greenfield projects when we create the product requirements document for the totally new project, or we add some new feature to existing application, or we describe the application that already exists, for example, and we want to write PRD for existing functionality. So this is just an example. But what is powerful about skills is that they are very, very flexible.

## 14:26

You can generally create a skill for anything you imagine, and they could be really advanced applications, not only short instruction like this SKILL.md file. This is another example of the skill that is like mega skill, very, very big skill. This is the skill for legacy code. And you will see that here we have not only this SKILL.md, we have also templates, we have scripts. This is very important. We have some references. We have some assets. So we can have much more inside the skill. The skill could be very simple but could be really advanced application. And this is the new type of application because it can merge together and use the best from two worlds. You can use the flexibility of LLMs.

## 14:27

So you can use these instructions in markdown files, these references for specific situations, some workflows and so on. But you can also use some scripts that could be deterministic and you can let your agent use this script that the script will work always in the same way. So you can merge the two types of programming, yeah, the new type of programming when we are programming in English, we just describe as instructions in English what we want the agent to do. But we can provide to the agent also a lot of tools that could be used by this agent to do something in deterministic way. And it could be like here that you can create some RepoMap, some repo graph of code, for example. We have a lot of instructions here for specific types of workflows inside legacy code. I will cover this skill very soon in more detail.

## 14:28

But this is also possible inside the skills. It can even have, this skill also has the binary with Rust binary because I created this skill to work with very big repositories. I have a client that had repository that was 25 years old and they have thousands of files with thousands of lines. So the Python scripts were very slow for that repository. So I created for some of these workflows to analyze the codebase of this repository, I created Rust binary that is doing this five times faster than Python scripts did. And you can have this type of instructions that agent, for example, download some binary to do some work also inside this skill. Okay. Sorry, we will cover this now in practice.

## 14:29

And there are multiple ways to install skills. The best skills generally are the skills that you created yourself, because the best skill is the skill that you created after you did some work with your agents, yeah. So after you provide some instructions for the agent, after you correct some mistakes the agent did, for example, for tests or for some other parts of the application you work with, when you already get there with the sweat, with all the problems you had with the agent on the road to getting the final result, you can ask the agent at the end of this process to just create the skill and use all the knowledge, all the lessons, all the mistakes the agent did or the corrections we provided to the agent, to prevent this type of mistakes in the future, because the skill can describe everything and can provide the workflow based on the process you did manually with your agent, and this is, in my opinion, the best way, and most of my skills are just skills I created myself.

## 14:30

In this way, I don't use many skills from other people. Most of the time I use these skills only as a template, as some kind of idea how the skill can work. And I customize these skills for myself, for my own workflows, for my own repositories. And good idea is to create some kind of GitHub repository as the one I provided to you, because you can then just have and share your skills with the company, with the team, co-workers in your team, in the project. And but there are of course a lot, millions of skills created by other people and some of them are very good so we don't need to always figure out everything by ourselves, but most of them in my opinion are very good starting points

## 14:31

but I customize them sooner or later. Almost all the skills I use are my own version of the skills I created based on some other skills and some other people ideas. And here is the skill search engine, but also manager. Okay, we'll cover it soon. Yes, [participant]?

**Participant:** Yes, quick question. Will a skill be loaded automatically if I do not use the command and just ask, for example, create the PRD document?

## 14:32

Most of the time, yes, but it's not guaranteed. This is the downside of skills. Because there are multiple levels in every harness, you have some things that are totally automated, like hooks or permissions. So we have these Assisted permissions, but we can also get inside some customization of the permissions. And we can customize these permissions just by allowing or disabling some tools, and this will work always because this is deterministic code, yeah. The other layer, there are also hooks. We'll cover the hooks—I'm not sure if we will have enough time to cover it in detail, but you have examples of hooks inside my repository, so I will send you a link. So hooks are another thing that you have the lifecycle of the harness,

## 14:33

so of the agent, of it's starting the session, it gets the prompt from you, it can use some tool, it can provide your answer, it can stop working. And we can attach hooks to every stage of the lifecycle of the harness of the agent. And you have some hook examples here also in the repository that you can also for Copilot and for .NET. And this is also deterministic, it will always work in the same way because this is just deterministic code, yeah. The AGENTS.md files and the instructions are provided automatically. But they are not as deterministic as hooks or permissions are, because they are not only the deterministic code, they are instructions in English, or usually it should be in English.

## 14:34

So we can be sure that this instruction will be provided by the harness to the agent, because the harness will always provide these instructions from the main folder if we are in the root of the repository, this instruction will be always provided. Same with if agents start working in some nested directory, it will be always provided to the agent. So we have guarantee that it will be provided, but we don't have the guarantee that the agent will follow this instruction, yeah, because the agents are not deterministic. And if it's not following, sometimes we need to modify the instructions, we need to make them stronger. Sometimes we need to add them in multiple places, so it could be here, it could be somewhere also nested or repeated two times, or we can add some header or sometimes it works to just say important.

## 14:35

And here you can add some very important information. It also works for the attention mechanism. So if you make something bold, if you make something capitalized, in this way you can make some information more important. So you increase the chance that the agent will notice this instruction. So don't do this by default. So by default you should just start with normal instruction. You need to do these types of optimizations if you see that agent doesn't follow the rule, yes, or some instruction. But these instructions will be loaded all the time by the application. And with the skill, you don't have this guarantee. So if you have some skills that are very important and you want the agent always or use them more often, you can add some instructions for the agent inside AGENTS.md file, for example, to

## 14:36

make sure that the agent will remember that this skill exists and it should be used in specific situations. But again, I will not do this by default. So by default, just add the skill, you should add this type of instructions only when you see the problem, yeah. If you will notice that the agent doesn't load the skill, then first of all, you should optimize the description, so the trigger of the skill. Maybe the description, the trigger of the skill is not obvious and not well defined and the agent doesn't understand when this skill should be used. So the first step, if you notice that the agent doesn't use the skill automatically, you can optimize this instruction, yeah, in description, because the name of the skill and description are provided to the agent

## 14:37

automatically at the beginning of the session. So when they start the session, they have the information what skills they have provided. And also the number of skills. If you have too many skills, if you have skills that are not always necessary, it's a good idea to disable them or provide them only, for example, on the specific repository level, not on the global level, because you can install the skills on the user level, global level, but you can install them also on the repository level. And this is something what I wanted to do with you now. But if you don't have so many of these skills, it will also help agents to focus, yeah, this attention will work better because they won't have so many decisions to make. So for example, if you will have skills that are doing similar things, it's better to decide only for one of them or maybe differentiate them better. And next step is

## 14:38

optimize this description or the trigger, it should be write as a trigger, so in what situation the agent should use this skill. And if you have noticed that in some situation it didn't, maybe you should add here example of situation and you can add this specific situation as an example when this skill should be used. And this is another way how you can increase the chance that the agent will load this skill automatically. And again, even if it will load this skill, we don't have 100% guarantee that it will totally follow the instructions here, yeah, because this is something still not deterministic. So if you create these instructions in the proper way, if you don't bloat, for example, this file, because this file should also be optimized, yes, so it shouldn't be too long.

## 14:39

If you have some instructions inside the skill that are not always necessary for the agent, you should move these instructions to references, this is the common practice. For example, if you have some kind of setup that is usually used only once at the beginning when the agent first time use the skill, you should move this setup to separate file, yeah, because sometimes this setup like here could be quite long, and it's necessary for the agent only in specific situation, so when the agent use this skill for the first time. So this should be moved to separate file. And similar with some very specific workflows, for example, in this skill, this is the mega skill, it has a lot of workflows, a lot of good practices and a lot of tools that could be helpful for agents when working in big repositories. You can

## 14:40

move specific instructions for specific workflows to separate files to keep this main file quite short, and this file will only reference specific files as you see here, and also here, when it should be used, yeah, in what situation this specific workflow should be used for this skill. So yeah, it should be loaded. The agent will have the information that the skill exists because it will be added automatically, but we don't have the guarantee that it will use it all the time. If it doesn't, we should optimize the instruction, the description of the skill usually. Sometimes we can add the instruction to use this skill inside AGENTS.md file if we see that the problem is huge and the agents often forgot to use it, and it's very important for us to use it in this specific situation. Then instead of adding these instructions inside the AGENTS.md, we should just reference this skill and just

## 14:41

make stronger the instruction that the skill should be used in specific situation. But this is the last resort, yeah, so you should add this to AGENTS.md only if you try other things to optimize the description, for example, of the skill, and it didn't work. And of course, we can always just use it manually and then we have guarantee that if we just use it like write PRD in this example right here, then of course it will be loaded to the agent's memory because we just triggered this manually. But this is also, in some cases, this is the best way to work because some of the skills are only the skills that I want to use in specific situations. So unfortunately, in Copilot, it's not possible, but maybe it is. I will check. Maybe there is some research about this. I will check. Maybe I'm wrong.

## 14:42

But in Claude, and you can use Claude, remember that you can use Claude all the time. You just need to switch to the Claude. In Claude you can optimize the skills, and you have this interface here just by getting to the skills here with this command. And it will work also when you will be—oh, maybe it's not handled by this interface, probably it won't be here. Yeah, it's not here, but it will still work, the configuration will still work, it's just not handled by the interface. But the harness is the same, so the configuration will work. So you can customize in Claude the skills not only by enable or disable the skills as you can inside—sorry, I will get to the skill I wanted, maybe. Sorry, I have too many of them because I was installing some

## 14:43

some plugins recently. Sorry, oh here it is, sorry. I should use the filter. So here are the skills I have on the user level, and in Claude, if I have some skills that I only want to use them manually, in Claude you can use the space to optimize it. You can either provide only the name without the description to optimize the context window, or you can change to user only. And when you set this user only configuration, this skill won't be listed for the agent. So agent will not know that this skill exists. I can only use this skill manually, yes, by using the command.

## 14:44

And this is one of the ways also to optimize it because for some skills it's generally better to have this skill only used manually because we don't want the agent to use it without us. There are some skills that should be optimized in this way. In this harness, in Codex, you don't have this ability to change the visibility of the skill, but you have these customizations here and for the skills that you have installed you can just disable some skill, yes, so you can delete—no, no, it's not even possible to disable, you can just delete the skill, yes, so it's not possible now. But if you will use the Claude Code harness

## 14:45

it will also work with the customizations for Claude, yeah, so you will use the config for the Claude. And Claude configs allow here in this settings, Claude settings file, it allows, for example, to enable or disable some skills. So we can add skills object here, and in the skills object you can disable or change the visibility of the skills, specific skills. Okay, sorry. Let's install this. You can search for the skills here. You will find a lot of skills for multiple situations, for .NET, for anything. So this is generally the biggest search engine for skills, so for example, for .NET, for anything you will like, for Angular.

## 14:46

So you can find skills specific for some libraries, for some frameworks. But you will find also skills for specific situations, for example, for security. If you would like to make some security optimization, some security audit and so on, you will find a lot of skills that will help you with this, with somebody's idea how to do this. And this is the reason why I don't use a lot of skills that were created by other people because usually these skills will be generic, yeah. When I created this repository with the skills for my courses, I had to make some compromises and I had to make my skills more generic. So the skills I used to work with before, my personal skills are more personalized for me. The skills I created here for this repository, I had to change them a little bit to make them more generic and to work for everybody.

## 14:47

generic and to work for everybody. So this is why most of the skills are good starting points, but sooner or later, in my opinion, you should just try to find your way to create your own skills, just using the best practices for others and for the ideas from others, but customizing them for yourself. Yeah, just some examples. And this tool is not only the search engine, it's also the skill manager, so you can use this tool to install skills, to uninstall skills, to update skills on multiple levels also, and you can use it to install skills for multiple agents, yeah, so it doesn't provide the skill only for one agent, like for Copilot. It can provide the skills for all the agents you work with, so if you work with many agents, it's also much more very useful to just have one tool to manage all the skills for all agents on multiple levels also.

## 14:48

And one more benefit of these skills is that first of all, it provides some kind of information about the popularity of the skill. It's not always that, you know, the popular skill is the best one, but it is some information. For example, this find-skills skill is not very well, I don't recommend it. It's only the first one because it's a skill from the company that created this skills tool, from Vercel, and they just suggest you this skill every time when you use this skill CLI tool. So every time you install the skill, they will just, for the first time when you do this, they will just suggest you to install it. That's why it's very popular. But in my opinion, it's not a good idea to make it so easy for agents to install and find skills because I want to have manual control over the skills I'm installing.

## 14:49

Okay, and for any skill you have here, if you will enter the skill, you will find the repository, because this is only the search engine, so it's not warranty that or some recommendation that these skills are good. It's just search engine, so it have almost two millions of skills currently, and it's enough that you will install the skill once with this repository, with this library, and it will be added to this database, yeah. So if I create some new skills in my public repository and I will use this tool to install my skill for myself, it will be already added to this database, yeah. So you will find a lot of very small, not popular skills. But sometimes even very niche skills, very not popular skills, could be very good, yeah, because we don't know who created these skills. It could be some experts in some area, yeah, so sometimes I even check less popular skills because

## 14:50

the popularity is not always the only measure we should take consider of when we are deciding about the skills. And the other thing that is very good about this tool is that it provides you the security scans. So when you're using this tool to manage your skills, you will always get the information also when you update or when you install the skill, also in terminal, when you just update your skills, you will also get warnings, for example, if there are some new security warnings for the new version of the skill. So this is another thing that is very good, and you will have this pass pass for three different tools. These are external tools that they use to just provide the audit for these skills. And for example, here is Snyk, a very good platform for dependencies and generally for security.

## 14:51

And usually Snyk will warn, but it doesn't mean that this skill is really dangerous. It just means that it could do something what is potentially risky, yeah. So for example, here it provides access for the agents to the browser, and generally providing access to the browser to the agents is risky by itself, yeah. So that's why the medium risk is here. And that's why they provide this warning. It doesn't mean that this skill is risky by itself. It just means that what this skill allow or explain agents how to use browser, for example. It's risky to let agents use browser. Okay, but let's install some skills. And this is generally the tool that is terminal tool. You can also use this my repository as your example for the future.

## 14:52

If you would like to create some similar repositories with your skills for your company, this one is on MIT license, so you can just fork it and just, you know, remove my skills and refactor this repository to use your skills inside it. And it has configurations for Claude plugins, for agents plugins that is used by Copilot and Codex. So you have something what is called Marketplace, but Marketplace is just the repository could be Marketplace that could be added to tools like Codex or Copilot or Claude, and you can just install the skills in easier way, also in the web, yeah, so also in the web Claude agents, not only on the local agents. So if you would like to create something similar, you can use this repository as some kind of example, you can just fork it.

## 14:53

But here is the instruction and how to install it with this skills CLI tool. And please use this command. It should be better. So you will find this command on the top of the skill, and please do this inside the project, because this tool can install skills on global level for all the agents you work with in all the projects. But in this case, I recommend that we will install it on the project level.

## 14:54

And generally, I think it's a good practice for most of the skills to install them on the project level, because this tool also creates a lock file, like you have lock files for other dependencies. These skills will be also installed as a dependency, so you can commit this lock file only to your repository, and everybody who will work in this project in the future will have access to this skill. So you can use the internal terminal here with this icon. It will open in our course repository. And then we can just use this command. There is also skill flag. We can provide the name of the skill, specific skill you want to install. We can even provide the asterisk to install all the skills, but for now I just wanted to show the interface, so we can just

## 14:55

use this command without specifying any skills. And what this tool does is that it only at the beginning clone the repository. It finds the repository. If it's on GitHub, this one is on GitHub, we just need to provide the organization name and the repository name, but it could be URL for any repository anywhere, and it could be also private repository, and this is very important, that you can create your private repository with your private skills, and if you have access to this repository and you will provide the URL to your Git repository here, as long as you have access to this Git repository, so your Git has access to it, the only thing that it do at the beginning is just cloning this repository. So if you can clone, this tool will work for your private repository too, because it's just cloning it locally in some temporary location.

## 14:56

And then it analyze the content of this repository. It found 11 skills and it can install them to all the agents you have installed here, so it's supporting 79 agents, and I have 60 of them installed in this virtual machine. So it can install these skills for all of these agents without me doing anything. Oh, I see that they changed how it works, because it usually gets to interactive mode, but now I see that it was totally automated. Probably this is the new version and they changed how it works, because usually we get to the interactive mode and we was able to select specific skills, and now I see that it just installed for all the agents I have.

## 14:57

For you, probably it will ask you the questions. You can use the arrows and space to select, but by default you don't need to do anything more because GitHub Copilot is here, and GitHub Copilot is one of the agents that is supported by default because GitHub Copilot supports the agents skills folder. And this is the best folder to install your skills by default because this is universal folder for all the agents. Not all, but for the most popular agents.

## 14:58

Could you please let me know if in your example it also just did it, or do you have the interactive form to select everything?

**Participant:** It just did it.

**Trainer:** Okay, so this is something new. We did it, I think yesterday, yeah, I used it yesterday and they just had to update it, and now probably we need to provide some new flag, so sorry, I don't know what flag I should provide to get to this interactive mode. But usually, so now it detects everything and, okay, sorry. But what it does, it generally copy the skills to the folder, and as we see, because we are inside the repository, it decided automatically now that it will install it locally, not globally, because it can install it globally also for your user, yeah. So it could add it here to agents skills folder on the user, on the home folder, and then it will be provided to all the agents everywhere on this machine.

## 14:59

But usually the best practice is to install the skills for the project, specific projects, if the skills are specific for the project, of course. And if you want everybody to share the same skills, because this file, when it installed these skills, it created the lock file that you can use now. I will show it. That you can commit and it has information for this specific repository. It could be added also on the global level, but in this case it's in this specific repository, with information about the skills that are installed, the source of the skill. So now all the skills are from my repository, but you can of course install them from other sources. And you have some commits and hash, so it helps agents, also this tool, to understand what is the version of the skill.

## 15:00

We don't need versioning, we just use these hashes and commit numbers to understand the version of the skill and to understand if it was updated or not. So in this way we can manage the skills later, and if we will need to update the skills, the only thing which we need to do in the future is to use npx update, and it could update on global level or on the project level. And this is the only thing what you need to do later if you would like to update the skills, or it could be added with global. And if you update them, it will also inform you if there are some new issues, and if there are some new warnings, it will also let you know before you will install them.

## 15:01

And for all these skills that we have already installed, you see also these Snyk warnings. So you can see that some of the skills I provided to you has these warnings, and you can click the link here, for example, for create design system, you can click this link to see why there is a warning for this specific skill. And this is because we use Playwright CLI here. So it's not that the skill is dangerous by itself, it's just using the tool that is potentially dangerous, because this Playwright CLI is very powerful tool that can use, for example, your browser with your profile. By default it doesn't, it use internal tool, internal browser, but it can use your Chrome, for example, with your profile, so it can use your logged in

## 15:02

user also. So this is potentially dangerous too, yes, also this is why they warn about this. Okay, now when we have this skill, I want to use it and one of the first things we can do with our agents when we have this skill already... Sorry, I will close it. You can start a new session for this repository. For now, we can just stay locally on this branch and let's use Copilot only. And we can use these skills, it should be available for you already. If not, you just need to restart the VS Code. Sometimes it's necessary to restart it to make the skills, to see the skills here.

## 15:03

The first skill I want to cover very quickly without going in much details because we don't have much time is the create design system, for example, just to demonstrate how it can work. So there is this create design system skill. And this skill instructs agents to install Playwright CLI. Okay, it may be blocked or something of your computer, so if it will not work for you, sorry, because if you can't install npm packages, if Playwright CLI won't be available for you, the default instruction that is inside this skill is to install the Playwright CLI. So in some cases maybe you will need to download the Playwright CLI binary so you can instruct your agents to do this. I will provide you the link.

## 15:04

**Participant:** Does it require admin privileges?

**Trainer:** The npm shouldn't, no. The npm doesn't require admin privileges, so it should work for people who don't have blocked the npm installation. But I know that in some companies, the npm, the npm repository, so the source where the packages are downloaded from, could be blocked sometimes. So sometimes there could be some filter that only some packages are allowed and so on. So if somebody has blocked the npm packages, the default method may not work because by default it use npm to install this CLI, if I remember correctly.

## 15:05

But in this case, maybe you can just instruct your agent to download the binary and instead like here npm install, just download the binary and unzip it. Agent can do this, yeah, and it can put it somewhere and add it to the PATH if you can add to the PATH. If you can't, you can add some alias to your profile, PowerShell profile, or just instruct you how to do this. But okay, how this skill works? Yeah, this is something what I wanted to cover now. Yeah, it will ask you if you will not provide the website, but what this skill does, as a demonstration, it generally will get any website from the internet and visit it and will save the assets and save the design tokens, so the small

## 15:06

pieces of information about the design. So like fonts, like sizes of the fonts, like spacings, like shadows, like colors and so on and so on. It will just save them in object and it will create also markdown file with a description of the design system. So that in this way we will be able to create a similar application in the future. So it's just to demonstrate that this is another type of the tool that agent can use. And first of all, you can provide any website you want. So you can provide your company website. I will provide Coders Lab website. Coders Lab, sorry.

## 15:07

And you just add it with the prompt, but you can also add only this time because this is specific situation, I would like the agent to show you what it's doing internally, so do not use headless. So you can use this prompt that you're provided to. You can just click escape and use rewind to get back if you already sent the skill name. But you can also do this as a second prompt, yeah, so you can also provide the address in this URL file, sorry, this input field. You can provide both the URL of the website, for example, your company website,

## 15:08

and the instruction to do not use headless mode, to use Chrome browser and show me what you do because usually I use it in headless mode because it's just better in most of the cases, but in this specific case I want it to show you how it works internally, so I don't want to use this headless mode. But usually I don't add this. I just use this one, yeah, and this is enough for this skill. And this skill have all the information internally, so we don't need to change anything. You can use some smaller model. Neon is very good. It could be even Luna or some Haiku. It will be enough, smart enough model for this task, but you can use something cheaper, yeah. You don't need to use some expensive model. And for this task probably medium will be fine, yeah, we don't need to change. There is no price difference for Neon, so it doesn't matter what the context size we will choose here. Yeah, I would choose Neon.

## 15:09

And what this skill does, generally provides all the instruction for the agents how to create this design system. So it has both instructions, but it also have some scripts that will automate part of the work because, for example, using this script, this skill, sorry, we are downloading the assets like fonts and sometimes it's just a lot of work for agent to download them. So I created some scripts that automate this process. And sometimes the fonts are also optimized in binary, so I have also the script to decode, so to make it easier for the agent in this specific skill.

## 15:10

I provided scripts to decode binary assets and to fetch binary assets, yeah, because this was the part that was a little bit more complicated for agents and sometimes they work fine, sometimes not, but this is something what usually could be automated because the way these assets like fonts or some favicons are provided are the same for every website, so or very similar, so we can just automate it without asking agent to do this manually. And this is one of the examples that you can use some deterministic code to do some things that could be automated with deterministic code because this is usually the cheapest way to do something, yeah. So the agent to do this will have to write similar script or to do something manually,

## 15:11

but by using this script that is provided, it can just download the fonts and download the favicon because these two elements are almost always the same on every page. And the only reference here is the setup, yeah. So as I said, usually the setup is the thing that we don't need to do all the time. So this kind of instruction could be also extracted to the separate file because agent need to do this only once. And all the rest is inside this skill. So in this case, it's quite simple skill also, maybe not very simple, but it's not very complicated. So it has all the instructions here with some examples how to use the Playwright, with some examples of assets it should download, of the output structure where the asset should be saved.

## 15:12

So it should create design guidelines file in docs and it should save the screenshot of the website, for example, in assets, save the logo, favicon, design token as JSON object because this is also good for agents to, you know, automate something to parse this object if needed. And we have fonts. Of course, be careful with fonts because some fonts could be, you know, on the license, so it could download it, but it doesn't mean that we can use it because some fonts are not free. But it can download the fonts and it can create the markdown file with all the details about the design system of the website. This is just an example how the skill could work, what it could be, how it could be created.

## 15:13

And as you see, not sure if... Maybe it's already closed, sorry. I didn't notice if it opened the website or not. Maybe it was opened and it's just closed, sorry. Maybe in your case you have seen that it was opened, but it could also open the internal browser, it's also possible, but not sure. No, not in this case probably. I'm sure maybe it's because I used this now inside the Visual Studio Code. I usually use this skill inside terminal and then it always opened the Chrome browser, but maybe it did and I just didn't notice, maybe it just closed it already. But as you see, in my case, it did another thing, it did the screenshot of the website, so we have some reference for the agents. We can of course ask it to make a separate screen for the mobile version, it's just, you know, one instruction inside the skill.

## 15:14

If I would like to have mobile version or only the header or some specific parts or footer, we can just instruct the agents to do this and it will save everything as you want. Yeah, it asks us if we agree to clean all the temporary files that are not necessary anymore. Yeah, I will just allow this. And even if you are in these Assisted permissions, sometimes it will either decide to ask you or the harness will block some actions, like this delete action is blocked and it's just not allowed, and the Assisted permissions just can't allow deleting. So because it wants to delete something, it will ask us and we can allow once. Or we can also edit the Assisted permissions settings and we can ask our... the best way is just to ask the agent to do this, yeah.

## 15:15

You can just ask your agent to allow deleting these specific files, for example, from specific... if you save these very similar files in the future, you can add some exceptions for these specific files, for example, or for deleting, I don't know, node_modules. If you will want agent to often delete node_modules and you don't want it to be blocked, you can ask your agents to customize the Assisted permissions. Inside this harness it will have instructions how to do this. And you can also do this as an example. So we can dictate this. If you haven't dictated yet, it's good to know that there is this microphone. It's not perfect, but usually it's good enough, so you can just click it here. I want you to customize my Assisted permissions in Visual Studio Code for GitHub Copilot and to allow deleting node_modules folders without asking for permission.

## 15:16

You can either click again the microphone and then you will just see that you have this and you can check it if everything is fine, and if there are some issues, you just, you know, fix them. But you can also just send it directly without checking, so you could just click this icon immediately. For example, here, node modules to call node_modules. This is just an example, yeah, but this is how you can also customize how it works. And usually it doesn't make sense to do this manually. Sometimes it's blocked, yeah, so some harnesses doesn't allow agents to do this, but even then I usually ask my agents to provide me some scripts that will do this automatically.

## 15:17

I just run this script, because it can run it itself, but it can provide me the script that I will just run and it's also much faster for me. So you can also use this prompt that I have sent you on the chat to allow deleting, for example, node_modules in the future. It should do this soon. Of course, the cost of doing this in this way is that I don't remember where it is, how it works.

## 15:18

But the question is if I really need to remember this, yeah, if I will ever need it again, yeah. Because when you work in this way, you just forgot a lot of details, yeah. You don't go so deeply in how things work. But in most of cases, you need to ask yourself if you really need to know these details, yeah. For example, you can always, of course, get there and see where it is. So you see that here it's in AppData. So for Visual Studio Code, it's saved for Visual Studio Code, not for the Copilot. And it's added in settings for the user, chat default configuration, and it added permission assisted instructions. So the customization to allow the Assisted permissions to allow the node_modules folder. But I'm not sure if it will work, to be honest. I think that it choose the wrong way to do this.

## 15:19

But this is something to test, because there is also different way by adding allowed commands. But because this one, as you see, is just a prompt. This is instruction in English that will customize how the Assisted permissions work. But I think that this is not the right level to do this. I think that it will not work, but we will just check it. Maybe it will add it in a few places, because now it's asking me, it's asking me if I allow to do this, to add this here. Yeah, it adds something more to... No, okay. We'll see. You can always ask it to test it, of course.

## 15:20

And in this case, I think that we can ask him to test it if it works, but I think that it need to provide the different configuration for this specific case. But I just wanted to show it as an example, yeah. You will need to figure out if it works. If it's not, of course, you should just ask it to find the way that will work in this case. Yeah, we can just send another prompt.

## 15:21

I'm not sure if the way you did it will work for deleting, because delete could be blocked on the higher level and maybe we should just add to allow commands the specific command as we do when we use manual mode, when we can allow specific commands. So not only the assisted instructions, but also the specific commands that will not go to the Assisted permissions at all, that it will be allowed on the higher level. I generally dictate almost all my prompts currently. Maybe not all, but most of my prompts is dictated currently. It's generally just faster most of the case. The issue is that sometimes I need to, you know, check if there are some mistakes, but usually it's faster either way.

## 15:22

If you will find some small mistakes, like here it should "adjust add to allow specific commands", "adjust how to allow specific commands", I meant. But usually agents will figure out what you mean, yeah. Yeah, I was right here, yeah. It confirms that I was right. So it will add it in some other place. Okay. This is something what I thought that should be done. So you have this auto approve and you can just create some kind of regex here, yeah.

## 15:23

And this is the place that will not go to the Assisted permissions at all, yeah. So it will just skip the Assisted permissions. It's in the same file, but this was added here in the end and this was added here to auto approve. So probably something like this. Of course, again, we will need to check if it works, but probably this is the correct way to do this. And this is in this file. The problem is that it will work only for Visual Studio Code, when you will use the...

## 15:24

...GitHub Copilot, it need to be saved somewhere else, yeah. It has very similar settings, but it won't work for GitHub Copilot inside the CLI tool. But you just need to ask this agent to do the same thing and it will just add it to the place where will be specific for GitHub Copilot SDK or CLI. I think that it would be even better to do this also there, because this is for chat. And yeah, it will work, but it will be better to add it to GitHub Copilot CLI configs. But okay, don't waste more time on this. This is just optimization. Okay, and in this way you can also ask your agent to modify, to customize how this auto approve works or how the Assisted permissions works.

## 15:25

I will send you this as an example also in the chat. Okay. And now we can ask, because I have this GitHub CLI configured, I can ask it to create a pull request with the changes and commit these changes and push them. So this is the next thing I will do here. I want you to create granular commits for the changes we did here, so separate for the permission settings and separate for the design system, and one more with our skills-lock file. I want you to also add this customization for node_modules folder to...

## 15:26

...repository level rules for Copilot CLI. Yeah, I will add this here too, to also show you too. The problem with most of these dictating tools that are built in inside the agents is that they work very well for native English, but they don't work very well for some other, if you don't have native accents, yeah. And I will show you very briefly the tool I usually use for this, because there are other models that are better optimized for different accents than native accent. So we can ask it to send... Ah, I forgot about pull request probably.

## 15:27

Commits. It didn't work pretty well. I will send it again, sorry. Yeah, and I will send you the other tool I use instead of this, because this one is not the best. At least not for my accent. Okay, this should be fine now. Ah, I forgot about the pull request.

## 15:28

You can always stop it like now, and just edit it if you make some mistake. Usually it's better than to add another one, because it didn't even start working here. And we can ask, for example, to add the screenshot of the homepage to the pull request. It could be also video, but it's more complicated, but you can also embed the video, for example.

## 15:29

And what we have now, we have these design guidelines. It just describes where this comes from and some assets that were saved here, and the colors, where these colors are used, what are the names of the colors used. So generally something what will help the agent to create very similar interface for any application we will work on. Treat it just as an example, yeah, it could be much more complicated, it could have much more details here, but it's mostly to show you what is possible with the agents. And we have these assets here also. So it downloaded the favicon, the logo.

## 15:30

Yeah, I will add it. No, usually I add the AGENTS.md... agents folder should be usually added to the gitignore, so we can gitignore it. For example, you can always, you know, add the specific instructions here.

## 15:31

Yeah, this is what I meant. Right, and in the same time, when it's committing, you can work on the other topic. Okay, it's asking me again. This is something what is a little bit annoying with this Assisted permissions, because of course you can customize it, you can add more specific instructions, you can adjust what we did now to make it less annoying, but generally when you will use the Claude harness, it's asking you for permissions much, much less often.

## 15:32

make it less annoying, but generally when you will use the Claude harness, it's asking you for permissions much, much less often. Because this Assisted permissions, at least without the customizations, it's asking you for permissions very often. So it's not very good for totally automated work, yeah. It will just ask you very often for your decisions. You can, and this is something what I mentioned for this manual mode, that this is potentially dangerous, so be careful with this, because sometimes it will also, in this manual mode, but also here, let you add something to always allow something, but be very careful with this, because if you add it to always allow something, it will not use the Assisted permissions at all, yeah. This is the same way as we did with this node_modules, that it was added with some regex to don't get into the Assisted permissions at all.

## 15:33

And if you will not understand very well what are you doing, it's potentially risky, yeah, because you can allow something that will be always skipping this judge, this automated agent. So usually you can do this, of course, when you understand the risk, but you should be careful with this. You can do this in this session only, but you can also add it to the configs that it will always allow in the future. But this is doing what we did with node_modules, yeah. It will just add the customization for the future. So make sure that you fully understand what you do. Usually it's not a good idea to do this, but of course sometimes, yes.

## 15:34

And while it's working, you can, yeah, it's hard to show it here, but okay, let's ignore it for a while. You can always start the new session. You can start from some pull request, but you can just start automatically here. And this session will be still working in the background, and you can start the new session. And if we are working on the same part of the code, on the same repository, and if you are doing different tasks, different job that can interfere, that can modify the same files, you have something which is called worktree. So instead of normal branch, you can use git worktree. But generally I use it only when I really have to because it's not without cost, yeah. The worktree is just the branch with the copy of the code.

## 15:35

This is the, maybe not very precise, but the way how is the best to understand it, in my opinion. So the normal branch is working on the same folder, in the same folder on the file system. But the worktree is the specific type of branch that creates a copy of the code in different folder, yeah. And it has some pros, so we can use it in specific situations. And this is something what is built inside Git. It's not from any harness. It's something what is inside Git for a long time. It was here before the agents, but most of the people didn't know. For example, I didn't know that it exists because it just wasn't needed very often. But with agents, it's much more often that you want to work on the same projects in the same time on different tasks.

## 15:36

And then you can use this worktree. And this is, as you see, just a command. So you can use the interface like we have here, just to create a worktree. The interface, the pros is that it will be more deterministic, so it will work always in the same way. But because this is just a command, you can also ask your agents anytime to create a worktree. It could also decide to create a worktree during the work itself, because worktree is just a command git worktree and you can add a worktree and you provide the folder where the worktree will be saved. And this is one of the issues that most the different tools, different harnesses use different folders and there is no one standard for them. So when you work with multiple agents, you will have a mess, yeah, because you will have worktrees in multiple places, yeah.

## 15:37

And Copilot fortunately usually do this in the same way. So it will just create a copy of the repository next to the original folder and will add just worktree name to the folder name, and it save all the worktrees inside this folder, but other agents do this different way. So sometimes when you work with this worktree, you will have multiple worktrees in multiple places and it's hard to... Fortunately, Git track this worktree, so we can use Git to find all the worktrees, but it's a little messy. But generally, if you are working on the different tasks in the same time, and you want to continue this work while other agent is working, you can create this worktree because then this agent that you are working with will have the copy of the code. The other drawback is that it needs to install the dependencies.

## 15:38

So if you want this agent to work in full development life cycle, if you want it to make tests, run the development server, make some builds and so on, it will just have to install all the dependencies again. Sometimes it's possible to optimize it a little bit, but we will not go very deep in this. And the other problem is that they may start, for example, builds or some developer servers in the same time. So if you work with many agents in the same time, you can have multiple builds on your machine at the same time and multiple dev servers running at the same time. So it will use your resources much more. And this is another reason why the best way to work with agents is on the separate virtual machine or some separate physical machine or some virtual private server, for example, yeah.

## 15:39

Because you have separate resources only for agents in this way. Okay, for example, if you would like to start to work on something new, I would just want you to show you the legacy skill. You can type the legacy here and ask it to explain what is possible here. You can always start to dictate even if something is here already, it will just add in the place where the cursor is. Explain what we can use from the legacy codebase workflow skill to let agents better understand this codebase and the application. And for example, I would like you to also generate the RepoMap, the Repomix and the graph of code.

## 15:40

And please show me the graph as HTML visualization in my browser. There are example tools, I will explain them a little bit, but for example, if we would like this agent to work in the same time on different parts of the different tasks, if there is a risk that they could try to edit the same files in the same time, we can select this worktree and then it will create the worktree. And you can...

## 15:41

Here's the prompt that you can try to dictate or write something similar just as an example. And it now will use this skill at the same time, and we can run two things in the same time, and it will create the worktree first, as you see. And it created it, as you see, in... Oh, this time it's... No, no, no, it's the... Sorry, not this one. Oh, this is the skill, sorry. Oh, I can click it. Yeah, this is in worktrees. And fortunately it still works in the same way, because I was afraid that maybe it will do this in different way this time.

## 15:42

Because it's changing quite often, unfortunately, but fortunately this time it's the same as the last time I used it. And as you see, it just created the folder next to our repository folder with the worktrees name added in the end of the name for the folder. And inside this we have just a copy of the folder, but please notice that we have git file, not git folder, but git file, because it's not full repository, it's only the copy of the code. And we have this git directory, and this file is just pointing where the git folder is from the real repository. And we have worktrees there, and all the information about this worktree is saved here.

## 15:43

And if we will get to the normal repo and we get to git folder, we see this worktree and we have all the info about this worktree here. And this is important to remember that we shouldn't just delete the worktree folder, yeah, because it will break Git a little bit, yeah, because Git still has the information about this worktree saved here. So we should use the command to delete it, yeah. Don't delete it manually. Okay, it may ask you some questions for this other skill. If you don't want to waste your tokens for this exercise, you don't need to do this, but I will explain what it does a little bit and what is possible with this specific skill.

## 15:44

Yeah, so for example, the RepoMap and the Repomix has different settings of how deep, how detailed the RepoMap or Repomix should be. And generally, RepoMap is just one file that has in one file information about all the files from the repository. But of course, in a very simplified way, it's just a map. It will just provide the names of the files with some symbols that are inside the files, for example, with some function names, with some classes, with some enums and so on. We can customize it also. But the idea is that for big repositories, sometimes it's better for the agent to have one file that it can just read at once. It will be much smaller than the whole repository. It will not force the agent to read multiple files.

## 15:45

It will just have one file where it will have very simplified version of the whole codebase. And the Repomix is similar concept, but Repomix is providing whole codebase. So it's not only the map, it's whole codebase that could be compressed also, but this compression algorithm that is used by Repomix, this is not my idea, it's something what I took from other repository of course, so Repomix is here. And the Repomix will... It can either provide the full code without changes, but in one file, because then you can load this file and for small application or for some module, because it could be for a module, you will have one file with whole codebase of this module. You can remove comments, you can optimize it a little bit, but it could contain the whole code

## 15:46

in one file, and then you can just load this one file to your agent. Usually it will need the 1 million context window and it will cost a lot because it will load every data at once. But in some occasions it's a good way to let your agent understand the whole codebase at once, yeah. It doesn't need to go to every file separately, it just have one file and it can just analyze this one file. So Repomix is just one file with whole code, and RepoMap is the concept I borrowed from... It's my own implementation in Rust, but this is the concept I borrowed from one of the most popular

## 15:47

pair programmer or one of the first AI tools for programming. The project is that unfortunately currently because agents, it wasn't agents, it was something before agents. It was just helping, working with LLMs. It was some kind of agent, but not the same as the agents we have now. They call this pair programmer. It just provides a lot of tools to help you work with the codebase. And one of the tools that I liked was repository map, so RepoMap. That was just one file where you have the files we have in your repository with some basic elements, yeah, so you don't have the full file, you have just what is inside this file, some kind of map. And this is another concept that will help your agents to load one file

## 15:48

and have the general information about what this application does. And we can add some compression levels, and this is what the agent is asking for. Yeah, I would choose without comments to make it smaller, to just save tokens. Usually it will be enough, yeah, because it's not that agent shouldn't use these files to program, yeah, it needs them to understand how whole the application, how all application works, yeah, at once. It could be done, as I said, for microservices or for some modules of the application too. Yeah, maybe without tests, maybe it will be enough, just the source. Also to save the tokens, yeah. This is the decision you need to make, of course, but

## 15:49

yes, and we want to add the short pointer that this file exists, yeah, because when we will create these files, the agent should know that these files should be used. So yes, I will add them. And the skill again provides all the information the agent needs to do this. So I just use this skill and it just follow the instructions from inside the skill. For example, the skill instructed to add this instruction about these files to AGENTS.md, because this is not the idea of the agent. This is my idea. I want these files to be added to AGENTS.md because if we will not add it, the agents that we work with will not know that these files exist.

## 15:50

One more thing maybe while we are here, before I will let him to work further, we can ask your agents to use subagents anytime. And this is another concept I want you to use very often, because for example we can use some smart model like Neon is very smart model currently, one of the best, and that could be your orchestrator, the model you work with as a manager, but you can ask this model to delegate all the work to subagents. You can add it also to your AGENTS.md or to your general instructions on the user level, as we said before, you have this copilot-instructions not here in the repository, but also in the user folder. And you can add it there if you want, but you can instruct your agent to by default delegate all the work to subagents.

## 15:51

If you will help your agent to decide by the type of work what type of agent should be used for this specific type of work, you can, for example, instruct when to use Luna, when to use Haiku, when to use Sol or Neon or Opus. Usually I use Opus as my orchestrator, as a manager, and I delegate most of the work to Sol, Luna or Haiku, because usually as workers these models are good enough, but they just shouldn't make any decisions. They should just get the information from the main orchestrator and just do the work that was delegated from the orchestrator, and orchestrator as a smarter model should make all the decisions. But Neon is also good as orchestrator and it's a little cheaper than Opus. Okay, so I can dictate it here.

## 15:52

You remember to delegate all the work to the subagents. Do not do the work yourself. The subagents should generate these files and install everything. Maybe it can install here because it's already started, but I will allow it to install because it wants to install the Graphify. Graphify is one of the tools to create a graph of the code. I will show it very soon. I'll just allow it. And again, this Assisted permissions is not very great because recursive deletion. Because as you see, sometimes it's quite complicated, yeah, I need to spend a lot of time to understand what I'm doing here, and that's why the Assisted permissions is better, but here it blocks again because it wants to delete something, and I don't even see what and where.

## 15:53

Remove-Item stage, it's here, directory. Okay, so it wants to delete the file it just downloaded temporarily, because it will first use this file, the my package from my... this is the Rust binary, and then it wants to delete it. I'm not sure if it was necessary to delete it, but okay. I will allow it, but now you see why we should have the Assisted permissions customized better. It's generally safer because now I will have to understand everything what is happening here. And anytime you can also send a new prompt to the model. Okay, thank you, [participant].

## 15:54

If I remember correctly, we have one hour, yes? More, or am I wrong?

**Participant:** Yes, you're right.

**Trainer:** Okay, yes, thank you. Because we cover the Claude and the code review very soon. Let it work now, and I will just get back to this session now, and I can just see what it wanted here. Okay, so it wanted to customize this settings.json. And these Assisted permissions, you need to really customize it very well to make it useful, because by default it will ask you a lot. So that's why I recommend to at least test the Claude harness, the Claude SDK.

## 15:55

That's why I'm here. And really, sooner or later nobody reads it. It just will take so much time and sometimes it will be so hard to understand. This is not very long, yes? So in theory I could read it, I could understand it, but it will take time, and it will be also very boring, dull work, yeah. So that's why the better the Assisted permissions on this Autopilot mode is, the smoother is the experience, yeah.

## 15:56

Because it's really hard to work in this way. And skipping this, going to the allow all is also not a good idea, yeah. So you have to either customize these Assisted permissions with much more, you know, your own permissions that you will allow more by default, or you should try Claude because Claude will not ask you that many times as Copilot does.

## 15:57

Okay, and this is committed and it created the pull request. So when you have this GitHub CLI configured, you can anytime just ask for the pull request. And we have this pull request here. Yeah, this file is quite long, so it wasn't best file to add it here, but yeah, just to show how it works. And we will cover the code review soon, how we can configure it here. And it created the description, added the screenshot, and created three granular commits as I asked for. And usually I check the code here, yeah, so most of the time I even don't check it very deeply locally. Most of the time I check it on the code review.

## 15:58

Okay, maybe it also finished for you already. As you see, this is only the visualization for us humans, because it's not necessary for agents to have these dots and this visualization, we don't need it. It's loading, yeah, so it still didn't load, so we need to wait a little bit. But when it will load, you will have the information about all the nodes, or maybe it's... no, it's still loading, I think, yeah. Right, we can click some of them, and generally you have the visualization of the code as a graph. So you have the connections between the specific parts of the code, the specific files, but also some classes, functions and so on,

## 15:59

where what is used. And it helps a lot agents to understand the structure of the code also and how the code works, and what should be modified, for example, when it edits one file, what other files could be depending on this file. So this is one of the ways that we can provide some another tool for the agent to better understand the code. This is, as I said, visualization for us, but what agent... And you see also the browser, yeah, so this is the inside built-in browser that agent can open anytime inside here, or of course it could also open it in Chrome, but I asked it to... I didn't specify where I want it to be open, so it opened it inside the built-in browser by default. And we can

## 16:00

as you see, use this annotation. We can just... in this case it's not our application, but if it will be application we are working on, you can add this, use this to add annotations, for example, I would like to, I don't know, have some different types of buttons here. I can just select the item, it selected this specific div, and I can write what I want to change in this specific element. So this is something that is also useful for frontend development. And you have some other options here also. There was screenshots, yeah. You can also make screenshots if you want. Generally agents are very good with reading screenshots. There are some even research analysis that

## 16:01

they often are better in understanding screenshots than they are in understanding text, yeah, so. And this is sometimes counterintuitive, but current models are very well optimized for reading images. And images are a better form of providing information sometimes, because images have compression and text doesn't. So the same information as a text could sometimes take more tokens. I know that it's counterintuitive, but this is how it's optimized for some models, that the same information, the text even as image, could take less tokens than the normal text as text in Word or even in text file, yeah, in TXT or markdown file. Because the normal text is like a bitmap, yeah, it's just every word, every single character, one by one, yeah, it's just like a bitmap so it takes a lot of space.

## 16:02

character one by one, yeah? It's just like a bitmap, so it takes a lot of space. But the image, the scan of the same text, is optimized. If you use some JPG or PNG or something, it's optimized. And it's not the same for every model, but for some models, the screenshots of the text or some application will take even less tokens than the text itself. This is something what is also interesting. That's why you shouldn't be worried to send screenshots to agents because these screenshots doesn't take as much data as you think because remember that they don't read the file. There are some mechanisms that

## 16:03

generate the tokens from this file and the tokens sometimes will not be more, it could be even less tokens than if you will provide the same information as, for example, some description or some text just like would select, for example, yeah. And the other thing is that it will also provide much more information, of course, yeah, because of course it provides more information than only the text itself, yeah. Okay, it's here. Okay, this is something what I just wanted to show you. But this is one of the tools. You have in this legacy skill a lot of other tools, we don't have time to cover all of them, but you can just ask your agent to explain what tools are available in this skill and you will find a lot of tools that will help your agent to analyze big repositories, work with microservices or some other applications, some legacy big applications.

## 16:04

Okay, so we can commit this again. Ah, it's open here too. I will push the changes too and send you a link. Commit that files and please create a new pull request. The artifacts should be ignored, but the code graph and Repomix and RepoMap should be added to our repository and added to AGENTS.md.

## 16:05

So this is something what you can ask now. Ah, forgot that I mentioned that I have different tool that I use for transcription. And this is Handy. I will just send you a link, we don't have time to cover it, but this is something what is much better and I just recommend it. It will work everywhere. And it's open source and local. So I really, really recommend this tool because it's free. And it's as good as some paid tools like Superwhisper or Wispr Flow and so on. It could be even better sometimes.

## 16:06

Okay, as I said, we don't have time to cover this, but this is something what I recommend and I use usually. And maybe I will only send you a model I use. I'm not sure for other languages, but for Polish, this is the best model I have found. And I did a lot of my own tests and also a lot of research about the models which will work the best for Polish accent and generally for Polish language, but also in English it will work better because it understand Polish accent better. So sorry, I don't know for other languages, but for Polish this is the model I can recommend. [participant], it will be recorded, yeah, there will be video, so you will get the video after and I will provide all the links and everything in the video. Ah, sorry, in the repository. Everything will be in the repository.

## 16:07

Okay, this I will not spend more time for this, but this is also very fast, yeah, so it's really something that I recommend to test. Oh, rebooting, okay. Yeah, so send your work to GitHub and commit everything maybe too. Thanks for information, [participant]. Okay, so we have the other pull request I forgot to send it to you. How much time? Okay, we have 15 minutes.

## 16:08

So here are the two code review pull requests. So here is the design system and RepoMap, the graph. Ah, forgot to mention what is inside. So for example, the RepoMap, you have some metadata at the top, you have some estimation of number of tokens it will take. So it takes around 6,000 of tokens. The report, the raw content is 24,000, no, it's characters, no, it's bytes. No, it doesn't provide tokens. Okay, with annotated report, so with this metadata, it takes 6,000 tokens. So the whole repository, whole application takes only 6,000 tokens, yeah.

## 16:09

Of course, it's not full code base, it's just the map. Ah, sorry, I have fixed this, but I see it doesn't work for this case for some reason. So it should not be here, it's just waste of tokens, yeah. But this is something what I thought that I fixed this. Maybe I forgot to merge the change. Okay, but generally it only provides some classes, some, you know, some elements of the repo that will help the agent to load only this one file to see all the important information from this code base. And of course it's not... Sometimes you may ask why we have just search, yeah, agent can just search, yeah. But to search, agent needs to know what to search for, yeah.

## 16:10

So this is the way where the agent can load just this one file and it may know from this one file what to search for, yeah, because it will see the names of the classes, the names of some other elements. Of course, there are many other ways to do this, but this is very simple way to provide the good context for the agents about the whole application or some module. And the other thing is the Repomix. And Repomix is not only the structure of the code, but also the code itself, but just as XML file. So you have this XML file where you have just file, name of the file, and you have the source code of the file, yeah. So this is a compressed version of the whole code base. And this is simple application, of course. For this application we could just ask the agent to analyze this directly. It's not big application, but it was used only as an example, but it could be used in the same way for much, much bigger applications, of course. And you will have one file that your agent can read and have all the information it needs.

## 16:11

And it's a good idea, in my opinion, to also instruct your agent that these files exist and that they can use them to understand the code base better, and you can also provide the number of tokens. So for example, for this RepoMap, it's only 6,000 tokens. For the whole code base, it's 50,000 tokens. So it's still small, but it's small because it's small application, yeah. So in this case, it won't necessary. And we have also this graph that provides not only this report, but ah, okay, I didn't specify, it provided only the HTML report because there are some other files that are better for agents, but this report is more for us. But okay, you can analyze what was produced later, we don't have enough time to cover all the details.

## 16:12

And to other tools, maybe I will cover one more tool that I really recommend you to install. It could be installed as MCP server. We don't have enough time to cover it in detail. This is something what I use most of the time for all my agents. So, but this is the tool that provides some kind of knowledge base and really great search engine, the semantic search and hybrid search engine, to search not only in the documentation but also in the code bases of multiple very popular libraries, but not only very popular because they have almost 200,000 libraries in the database. So most of the tools you use

## 16:13

probably you will find the documentation for them. Ah, sorry. For example, for .NET, anything which you thought about, you will find some documentation here. For example, for .NET, for Angular, but also for platforms like Azure or for operating systems like Ubuntu, for example.

## 16:14

Ubuntu server, Ubuntu desktop, yeah, you will find anything which is quite popular here. And you can also add your own docs here. The problem is that the tool is free for everybody, so maybe you can use it, but you will have to analyze the license if the big enterprise can use it also on the free tier. Maybe not, but maybe yes, this is something for you to analyze because on the free tier, I don't see any risks because you don't send any code there. You only use it as a search engine, so I think that there are not many risks to use it even in the bigger company with this backend. But if you, and for free, you have 1,000 calls, API calls, so 1,000 calls to the tools provided by this library for free for their database.

## 16:15

But first of all, they can provide you the enterprise plan if you need it. And you can have self-hosted version, which could be useful also for your own documentation, for your own code base, for example. So you can use this tool to create some RAG, so some retrieval-augmented generation mechanism or some knowledge base for agents to search, to talk with your documentation, to talk with your code base, because it allows agents to just ask questions. And this tool will provide answers. And it will provide answers in much more optimized way. So it will provide answer for your question much more with very precise answer to your question, not with some generic, you know, whole pages of documentations, yeah, so it will save a lot of tokens.

## 16:16

So even if you will have to pay for it, I think that it will be worth it. But the good information about this tool is that it's open source. So you can self-host it also, but you will not get the data access to their database, so you need to have enterprise plan to have it self-hosted with the database. So they will just provide everything to you. But you can create your own backend for this tool because this tool, the tool that is used by the agent directly, is open source and you can just install it and you can just use it with your agent and provide your custom database for the agent with search engine based on your code base or based on your documentation. And I have a free version for you also of this backend because I created this, and inside the skill for

## 16:17

If you like to use it, and I really recommend to test it, you can also use my ready-to... you can just ask your agent to do this and it will just create it for you. It will download the small embedding model. The embedding model is the model that creates the representation in tokens in the vector space, in the... it's generally the mechanism that allows semantic search. So the search that is searching for the meaning of the words or the meaning of the fragments of code, not by phrase, not by like fuzzy search or just normal search on the phrase. It's searching by the meaning of the fragments of the code, so it's much more advanced than normal search. And you can do this very simply

## 16:18

yourself because these embedding models are really small and really fast, and there are a lot of embedding models that are totally free, open source, and you can just create this type of tool yourself without much effort. And you can use my ready-to-use tool for this. Here is the... these are just Python scripts that just will create this for you. And there is also the referral file with retrieval setup.

## 16:19

And you don't need to read it, yeah. It's in the instruction for the agent, yeah. So you can just ask your agent using this skill to create this local base backend for Context7, and it will configure Context7 for you in the way that your agent will be able to search using the semantic search, the more advanced search engine, using your documentation or your codebase or codebase of many applications. It could be based on many applications, not only on one. You can just point the folders you want it to use as a source for the semantic search, and it will just do this. It's really simple, yeah. One of the things I want you to set in your mindset now is that you just need to ask, yeah. The main skill we all need to get is to

## 16:20

know what to ask for, yeah, because this is not obvious, yeah. You need to know what to ask for, yeah, but then when you know what to ask for, you can just ask and agent will usually do this. But the hard part is to know what to ask for. But if you know some basics, if you know what is possible, usually you can just ask for and you could be sometimes surprised how easy it is to do something. For example, to fine-tune the model or to create some LoRAs or some adapter for some open-source model. It's really simple now. Maybe it's not simple to optimize it because the data side is quite complicated, but the code, the coding side, that how to do this is very simple for the agent. For us maybe not that simple, but for the agent it's just simple task. Okay, sorry. We'll go further.

## 16:21

We don't have much time, so I will show you very briefly only the basics of my workflow for... sorry, it's not this one, the write PRD and write ADR. We will not cover it in detail because we don't have time for this, but I just want you to know, you will find more details here. I just want you to know that's okay. Maybe this one is quite important. You will find here also the visualization how the nesting of AGENTS.md file works for different tools, yeah. So for Claude Code, but here's for Copilot CLI. So when which tool is... which instruction is read, because this is different for different tools.

## 16:22

So this is the visualization that will help you understand how it works. Yeah, we'll find some best practices here, yeah, we'll have much more data here. I have also the skill for you, because I showed you that you can use this /init to create the AGENTS.md file, but I also created my own. Of course, it's mine skill, so it works fine for me because it follows my rules.

## 16:23

But if you would like to have some tool that will help you create some AGENTS.md files in the future that will be more aligned with how you want these AGENTS.md to be created, you can create similar skill for yourself. So this is the skill that you can use instead of /init. And for example, when I created these instructions in the previous session, I could just ask my agent now to... it was here probably. No, I don't remember what this... Ah, never mind. I can start new session. I can start back in branch because most of the time we don't need the worktree. Yeah, it's already on some...

## 16:24

We are not working on this design system anymore, so we can go back to main. And now I can ask the model, maybe I will switch to something cheap just to show how it works. And if I would like to customize the AGENTS.md files based on my instructions, I can just use this skill and it has my instructions, how, what are the rules I want agents to follow when creating these AGENTS.md files. And this is similar to /init, but it is much more customized for how I want it to work. Yeah, you could just do something like this, yeah, and it will just

## 16:25

refactor your AGENTS.md files based on your rules if you will create similar skill for yourself, of course. Yeah, I will stop it because I will have to give myself more credits very soon, but if you would like to test it, you can just test it. But I just wanted you to know that you can create this type of skills also. Yeah, this was already covered. Here you will find some popular skills that you can also consider. You asked about the optimization, so there are two skills that can help you also to optimize, to use less tokens. One is very popular, is Caveman.

## 16:26

But to be honest, I don't use it anymore. In my opinion, it was impacting the quality a little bit, yeah. They claim that it doesn't, but in my experience, it did a little bit. The skill is quite simple, yeah. It only instructs the agents to use less words, to, you know, signal over noise. So instead of using, like in this example, 63 tokens and some long sentences, you just instruct your agents to go straight to the point and just generate the same information, but with much fewer words, like 20 tokens in this example. And sometimes it works, but most of the time it saves some tokens, but first of all, as I told you already, the tokens generated by agents are not the biggest amount of the... for most of workflows you will

## 16:27

pay much more credits on input tokens and cached tokens, not on generated tokens, so it's not that expensive. So this is one of the reasons why I don't use it, and it also a little bit influenced the quality in my opinion. So sometimes it just works not as well as it works normally without this skill. So this is something to test. Maybe in your example it will work fine, but I tried it and I didn't like it. But I like this one and I can recommend it. It also helped to save tokens, but in much smarter way in my opinion. Because this is the laziest senior developer in the room, yeah. This is Ponytail, so you know, the hair. It just instructs your agent to be very lazy senior developer, but very smart developer, yeah, so it should be lazy in the very smart way. So it's following the, in my opinion, good practice that the best code is the code that was never written, yeah. So the code you wrote

## 16:28

immediately start to be legacy, yeah, and dependency and some kind of debt, yeah, because everything what you write, you have to maintain it later. So the less code we write, the better. And this is the skill that follows these principles and it just instructs agent to work in this way, yeah, that agents should avoid over-engineering, yeah. This is general goal of this skill, to avoid over-engineering. And in my opinion, this one works much better, so this is something what I use and I recommend.

## 16:29

Generally YAGNI. So you ain't gonna need it implementation. I will not cover it in detail, but this is also a very simple skill, yeah. So if you want your agent to always follow these rules, as I told you already, the skills are loaded on demand, yeah, so if it's fine for you, you can only use it when you want, so you just trigger it with this Ponytail, where was it, with just command, yeah. There are multiple types of this Ponytail, it could be ponytail-review, there are some other skills inside it, but the main one is just Ponytail. You will find the skills folder here, yeah. It's here. So you have some other Ponytail variants, but the main skill is here.

## 16:30

And the main skill is just one simple file with that simple instruction. And as you see, it's really, really short, so you can just use this as an example and add it to your AGENTS.md file if you want every agent, every time follow these rules, yeah. If you want, of course. If you don't want, don't do this, but you can first test it as a skill, and if you like it and if you want your agent to always work in this way, instead of the skill, you can just add it to your AGENTS.md file to let all the agents follow these rules all the time. But I'm not saying that it's good idea for everybody, but this is something what you can consider.

## 16:31

Yeah, this is also about building your own skills. As I said, when you have some session, you did something with your agent, usually it's a good idea to just ask your agent to create a skill in the future that will help you to avoid doing the same manual work again. So the best skills I have are the skills that I created just after I did some manual work with an agent, and I just asked him to use all the knowledge, all the mistakes we did during this session and create a skill that will automate this process in the future and help the agent to avoid the same mistakes in the future. It's just like this and it will create you the skill. You don't even need to know how it works exactly. But a good idea is to check the description, yeah. Description should be short and it should be created as a trigger, not as detailed description of the skill.

## 16:32

trigger, not as detailed description of the skill. Yeah, this is legacy, so I will not cover it. Yeah, you can create your own repository with skills. This is also a good idea. Okay, we'll cover a little bit MCPs, but very short. You generally have the MCP could be anything and you can add MCPs also inside your repository. So you can create just MCP file that will be generic for all the agents. And generally I think that this is the best way to do this most of the time. But of course you have connectors, you have many ways to connect MCP servers. But this one, this one file, MCP on the repository level, is something you can just share with your team and you can just provide some tools that everybody will use.

## 16:33

But this is something that you can also add to your GitHub Copilot cloud because MCPs could be also added there, but the agents that will work in the cloud can also use these files, so they can also use this later. But MCP, this is the generic file. I wrote for all the agents, but it's not true. Most of the agents support this file, maybe not all of them, but most of the popular agents support this file.

## 16:34

and you can just configure any MCP. So maybe you have noticed that in tools like Claude, you have these plugins, you have connectors. And this is good because you can add these plugins, connectors. Connector is just MCP usually, most of the connectors are just MCPs, they just use different name. And what is nice about this is just that it will work very easily for web, for cloud agents, yes, so not only for local agents, but for any agents you work also with cloud or for any other tool. And this file will work only for local agents or cloud agents that are using the cloud environment where they have this repository cloned, yes, so it will not work in normal chat like the connectors can. But most of the connectors are just MCPs, but with some user interface to make it easier to connect them.

## 16:35

But you can also configure them very easily for your agents and you can also very easily create your own MCP servers. So this is another thing that I want you to remember, that you can create MCP generally for anything that you want. So if there is no tool you would like to... if the tool you would like to let your agent work with doesn't have MCP server and doesn't have CLI tool, because if there is CLI tool, you can just let your agent use the CLI tool. But you can create your own MCP servers also because MCP server is just a protocol, it's Model Context Protocol, that standardize how we provide tools to our agents. This is just some kind of standard that tells how the tools should be provided to the agent. And you can easily create your own server.

## 16:36

So you have instructions here and your agents will do this with pleasure and it's not very complicated task for them. And MCP server could be generally anything because it can hide any database, it can hide any endpoints, some authentication. You can provide one surface for your agents to use different tools, different, I don't know, databases, source of information that will be customized as an MCP server. And if you will serve it for your team, for the company, this MCP server can have one way to authorize, for example, to create some token and to get access to multiple sources of information or multiple tools you want the agents to work with. It could be for some internal tools, for example, for some internal databases or something.

## 16:37

And the cloud agents, so the agents you can run in the cloud, also can use the MCP servers, yes. So you can just, for example, for GitHub Copilot... No, it's not this one. No. Okay, here we find the more information. You can configure the MCP servers also for your agents. It's the same object here because this is the standard object.

## 16:38

So this is for the cloud. And you can, as you see, it's the same object as we have here, yeah, it's just the same standardization. And you can define any tool as an MCP server. In theory it could even use any CLI tool, yeah, because for example here, this is MCP, so it is standardized to be MCP, but as you see, it use npx, so Node modules execution, so it's just npm package. And in theory, you can even use CLI tool here. You will need to explain your agent how to use it because it won't be standard like MCP are, but it works, yeah, because it will just need to know how to provide some flags to this MCP, but it will generally work.

## 16:39

But usually, of course, you should use MCP here, like here we have Playwright. I showed you already that Playwright have CLI version, but Playwright, this tool to automate the browser, also have the MCP version if you need. And here is the example for Context7, the cloud version, not for the local one. I told you that you can create your local version also, but this is for the cloud version and you just need to provide the token here. But this one is standard input output. So this is the local tool, yes, so you use it locally. This one is in the server, so the type is HTTP. And you will find for many, many tools some... So for example, for Atlassian, if you work with Atlassian, they have Rovo MCP and we'll just find the

## 16:40

the documentation and you provide the documentation for your agent or you use Context7 to let agent find this documentation themselves. And then you can provide this MCP server for any agent. You need to just authorize, authenticate, yeah. And you can create also personal access token for, for example, for Atlassian here, for Jira, for Confluence. And as you see, these are the same objects, yeah, as you see in the example for Copilot. So for any agent, for any repository, it will be for our course repository, we'll find the settings, Copilot, MCP servers. Sometimes you need to be

## 16:41

of course, the admin or something, you need to have the rights to edit this, of course. But if you have rights, or the administrator can provide MCP tools. And as you see, GitHub and Playwright are already provided, so you don't have to provide them because Playwright in this case is already provided here by default. So you can ask your agents in the cloud on GitHub anytime to use Playwright, and, no, GitHub of course too, but Playwright MCP. But you can add more MCP tools for agents like Context7, for example, here. And then you will have to add agent secrets for your agent to use this tool. So there are secrets here, and you have secrets for agents here. And then because, as you see here in this example, the Context7, so you can just copy-paste this, yeah?

## 16:42

You have this object. You can just copy-paste this here. And then you have to add this Context7 API key token to secrets. I didn't save it, sorry. Forgot. Yeah, but okay, it doesn't matter. You understand what I mean. And we can just add this here in agents and add this as a secret, not a variable, but a secret. And you create the secret here and you save the secret for Context7, for example, yeah, because it could be from Atlassian, it could be from any other source. So we can also customize these agents running inside GitHub Cloud here. And this is one of the advantages of this GitHub platform over Azure because in Azure it will be more complicated sometimes to do things like this. It's possible, but sometimes it will require more your work

## 16:43

because as I told you, you can run any agent as CI/CD processes in headless mode. So this is just some kind of automation that it will be easier for you to just make some few clicks and configure this, because enabling code review for this repository or these cloud agents, it's just very simple, yeah, you just need to do some clicks and it will work. You have even memory that you can ask your agent to remember something in the future. But you have also the ability to do this on any platform, for example, on Azure, because you can use your agents in this headless mode that we already described also. And as a very short exercise, I want you to ask your agent to configure this based on the examples we have in the repository.

## 16:44

You can just point your agent to the example folder. And we'll do this with GitHub Actions to make it simpler now, but you can ask your agent to also find a way to configure it for Azure. This is the example for Azure. We don't have enough time, so I will just make it simple and create it in GitHub.

## 16:45

And this is Qodo or PR-Agent. This is what I mentioned before. You will find also descriptions here. And here is the code. This is the open-source tool. As I mentioned, this is the simple way to add anywhere the agent that will make code reviews of your code. There are multiple ways to do this, but this is just one of the simplest way. So you can use it anytime because it's open-source and it's just the code that will provide some pre-configured agent that will work in any CI/CD process. And when you will use this example from my repository, you can configure it also for Azure. But in this example, we can just configure it for GitHub Actions, yeah, because it will be just simpler.

## 16:46

And here we have example of the configuration for GitHub Actions. And of course, we need to provide some tokens for the agent because it needs something to work, to have tokens from, so it needs some LLM. So I will send you the, sorry, the, sorry, I forgot the name, the API key for OpenRouter where I will provide you tokens for your agents just to let you test it. And okay, I will dictate the prompt and you can dictate very similar prompts as I will do now. It could be in new session. I want you to create GitHub Actions with

## 16:47

**Trainer:** PR-Agent to make code reviews of our application, of pull request of our application, based on below example, and explain me also what secrets I should set, and provide me instructions what should I do and where. So you can use this prompt. Luna should be enough. Luna is very smart model. It's model that is on the level of best models from like, you know, middle of the last year, yeah, so it's like Opus from one or one and a half year ago, yeah.

## 16:48

These models are really much better than it used to be. So the small models are as good as the best models we have one year ago. So it should handle this. And you will need to create the API key. So I will provide you the API key from OpenRouter so you have some access to LLMs. And this is one of the platforms that I use to share... it's just an application that provides access to multiple agents, to multiple LLMs or some other models. We don't have enough time to cover it, but if you didn't heard about this, I really recommend to try it. You can also use some free models here. And as a name suggests, it's kind of router, yeah.

## 16:49

So it's just routing to specific providers. It's just some kind of intermediary, but it makes it much easier to share your API keys because you have one place to manage all your API keys that you generate, and for example I use it for courses, but also for your applications, it's much easier, and for employees, for example, in the company. But also you have logs, you have, you know, a lot of data here, you can add observability here and everything. And the routing is also great because it can choose the faster provider. If some provider will have some issues, it will just route your application to the other provider that is faster at the moment, so it's usually also faster. And you can also bring your own keys, yes. So I have, for example, here my data from Azure, from OpenAI, from Anthropic, from Google.

## 16:50

So you don't have to pay anything for this to use it on small scale. It's for free totally. Of course you pay with your data, yeah, so don't use it for production, but for private things it's really great. For example, I use it in Handy. Okay, and I will generate the new key and will send it to you. No, no, no, sorry. I will give you five dollars here. And without any reset and with my models also.

## 16:51

Sorry. I will send it here because I will just delete it, and it's only five dollars, yeah, so you can use it now. And you can set it, you can also create your own account here, it will work. But for now just let's use, for example, Luna model. On production Sol is generally recommended model. I think the Sol model is one of the best for code reviews because it has this ability to focus on details and it's usually one of the best models for code review. It's not great for managing, so it's not as good as Opus or Neon for managing other agents for this orchestration.

## 16:52

But you can use it for code review. It's very good for writing code or making code review. That's a valid provider, okay. The example, okay. If you are on the private account, you should be able to do this. If you are on the company account, maybe you don't have ability to create the secrets. But I think that the model just didn't understand.

**Participant:** [inaudible] company account.

## 16:53

**Trainer:** Okay, so maybe you...

**Participant:** I'm on the company account.

**Trainer:** Okay, maybe you don't have ability to create secrets, so this is something that should be created by your organization in this case. But maybe I will just show it to you if you can do this. Because now when I have this created, yeah, I need to set this review API key inside the secrets for the GitHub Action. And it will just add the GitHub Action that will use this PR-Agent to make code reviews of any code, any pull request, on top of GitHub code reviews, but this one could be used anywhere. Okay, it wants me to add the Azure API key. No. Ah, forgot to mention that, sorry, I've totally forgot that I want you to use the OpenRouter API key.

## 16:54

Sorry, I forgot that by default I need to change it because I will not provide the Azure API key. So this is my mistake in the repo. It should be configured to use the OpenRouter API key, not Azure API key.

## 16:55

Okay, sorry. One of the habits I would like you to also create, because in the past I used to add this type of things to the to-do list, and I still do unfortunately because I have this old habit to add to-do lists. But this is something that I work in concurrently because usually the time you will use to add something to the to-do list is the same time to prompt the agents, yeah. So usually instead of adding something to the to-do list, sometimes, of course not always, but sometimes it's just better to add it directly to the agent

## 16:56

because it will just do the work instead of adding something to the to-do list. So I just did it to fix this for the future because it should use OpenRouter API key, not the Azure API key. So sorry for that, but it will be fixed very soon. And I will also update the... okay, I need to update also the limits, and we are almost out of time. So maybe I will provide you the link to the example, maybe it will be enough for you to understand how it works. So I will deploy this just after the course and I will create the update on the top of the repository here. I will add the links for the pull request and also I will create the pull request with this API agent configured and I will explain how to do this.

## 16:57

But just to make it quick, you just need to add this API key and also GitHub token, but this is something that you don't need to create because it will be provided by the platform. And when you create this API key, your agent will be able to... it will be just as another GitHub workflow. Ah, I have example here, so I will send you the example from these workflows. So you have Claude review, but you have PR-Agent review also. So this is something that already works, and maybe I'll show you how this reviews looks like when it's configured. This is for one of the examples of the changes I did in this public repository with my skills.

## 16:58

And when you have this agent configured, this is from Claude, so it's not OpenRouter, sorry, not the PR-Agent, but this is the Claude review. It can add some review here, it can add some review to files, to a specific part of the application. This one is from the Copilot. It's a little more advanced because, you know, it's their platform, so it's easier for them to create some customization. I will be able to do similar things, but it will take me a lot of time to, you know, make it that nice because I will need to explain the agents how to do things like this using the API of GitHub. But my agent also is able to add comments in code, yeah, so it's also possible for them to add comments inside the code. And as you see, the Copilot added some example just to commit suggestions, and you can do something very similar with our agents.

## 16:59

Even maybe on Azure, it won't be easy to create something like this that you can just click and commit. But to add comments in specific parts, it will be also possible on Azure with this example that I sent you the link before. And this is from PR-Agent, I think, finally. This is from the PR-Agent, and it can provide some suggestions, you know, and this is something that we get by default, yeah, so we don't need to do anything. You can get some suggested changes in the code, you can get even the prompt to ask your agent to do this. But usually I just send my agent the information. I have another skill for this, so when I have the pull request and I have already the feedback from agents that did the code review on the cloud here, I have another skill

## 17:00

that instruct my agents how to respond to the code review. And I just use the respond to code review. I just use this one skill, or you can even instruct your agent to use it all the time in AGENTS.md file, that after creating the pull request, if you would like to work in this way, in this AGENTS.md file where we describe the workflow for committing changes, you can explain that it should create pull request and it should push, and after, or not, because maybe you want to do this manually, but you can just add another point that it should wait for, should use

## 17:01

like you should use respond to code review skill and wait. Your agents generally can wait. They can just start some process that will wait for example five minutes or ten minutes, depends how long it will take, but generally they can wait, yeah. You can just instruct them that they should wait. And after creating the pull request, you can add instruction like this in your AGENTS.md that they should use this skill every time after committing, after creating pull request and just wait for the code review comments, yeah.

## 17:02

Just wait for the code review comments, yeah, and this key can instruct the agents how to handle this code review, how to respond, how to make decision, what should be fixed, what is out of scope and so on. Okay. I don't want to take more of your time. I know that it's quite late for you, so we can finish the official part of the course. I will send you one more link with the part where you have some things that will help you after the course. So you have this checkbox, some checklist, sorry, for the agents. So when you will like to configure everything, you will find some checklist what should be done in my opinion in the project.

## 17:03

You will find here also some decision table what should be added where. So when you have some decision what instruction should go where, you will find some table that may help you to decide. So this is one part, and I also created a special agent for you, or the skill rather, that is a course coach, and this coach have all the information. You already have it installed, so if you will just use this coach, it will help you to find everything what is where in this repository and to understand or how to implement this knowledge for this course or the examples, for example.

## 17:04

So you can just use this course coach and ask it for anything what you would like to do in your project, or for example, you can install this skill inside your project and ask it to help you implement the information from this course inside your projects. Just, for example, I don't have credits now, so it will fail, but okay, just something like this. And this course coach, this skill will explain everything to your agents,

## 17:05

what is available in this repository, what information are there, what skills are there, what examples are available, and generally everything. So you don't have to read it yourself. You don't need to search this repository because it's really big. You can just ask your agent to do this for you. Okay, if you have any questions at the end, please, as I told you, I can stay here much longer. So thank you very much for your patience and for attending the course. And I hope that you will manage to let agents work for you. We don't want work for them, of course. Hopefully it will not happen. But I wish you to make your agents do good work for you all.

## 17:06

And well, if you have any questions, you will find also the contacts for me on the course materials. You have LinkedIn and X or Twitter here. So I invite you also to connect. And if you have any questions, please don't hesitate to contact me. And if you have any questions now, of course, as I said, I have time, we can stay longer, but for the people who need to go, thank you very much for today. Sorry, I forgot about the camera. Thank you very much for today and, well, good luck with agents.

**Participant:** Thank you very much. Yep, thank you.

**Trainer:** Thanks a lot.

**Participant:** Bye. Bye.

**Trainer:** Bye, ciao.
