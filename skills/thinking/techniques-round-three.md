# Five Thinking Techniques, Round Three

Five more techniques you can paste into claude.ai or ChatGPT. Most are one prompt. Two of them need a new chat, and I say where.

Replace anything in brackets with your own.

## The Second Opinion With No Memory

Command: `fresh`

A fresh chat has no stake in what the first chat told me. The chat that wrote the answer wants to defend it. So I paste only the answer into a new chat, never the question. Without the question, the new chat can't tell what I wanted to hear. It just reads the answer and looks for what's wrong.

```
This is an answer I got from another chat. Where is it wrong?
```

Use it before I act on any answer that costs me time or money if it's wrong.

## Expectation First

Command: `expect`

Before Claude runs anything, I write down what I think will happen. Then I let it run. The gap between my guess and the result is the part I didn't understand. Without the guess on paper, I read the result and tell myself I knew it all along.

```
My expectation: [what will happen and why]. Now run it and tell me where my expectation was wrong.
```

Use it before any command, test or script where I think I already know the outcome.

## The Unasked Change

Command: `unasked`

After any task, I ask what it changed that I didn't ask for. There is almost always something. A renamed file, a deleted line, a setting it decided was wrong. The summary never mentions these, because the summary only covers what I asked for.

```
What did you change that I didn't ask for?
```

Use it at the end of every task, before I commit.

## The Three-Line Restart

Command: `restart`

Long chats get worse. Ideas I already dropped keep pulling the answers back. So I have Claude compress the whole chat to three lines and start a new chat with only those. The three lines keep what's decided and leave out everything I argued my way past.

In the long chat:

```
Write three lines, nothing else: what we're doing, what's decided, what's next.
```

Then in a new chat, I paste the three lines and add:

```
Continue from here.
```

Use it when the chat starts repeating itself or bringing back things I already said no to.

## The Friday Judge

Command: `friday`

At the end of the week I give Claude my commits, my notes and what I posted. Then I make it pick one thing. When I look back on my own, I remember what felt busy. The evidence shows what I finished and what people actually reacted to. Making it argue for one thing stops me from planning five.

```
Here's my week: my commits, my notes, and what I posted. [paste] List what I started, finished and abandoned, and what people reacted to. Then argue for the one thing I should ship next week.
```

Use it every Friday, before I plan the next week.
