---
name: attention-is-all-i-have
description: "Decides how a technical explanation is presented, so that the reader's effort goes into understanding rather than decoding: symbols explained where they appear, formulas laid out properly, things that are read together placed together, colour and figures used to guide attention. Use it whenever you explain or compare how a technical mechanism works (science, engineering, computing, AI and so on, with or without formulas), explain a formula, notation, architecture or derivation, or make teaching material about one, even when the user only asks how something works, compares two techniques, asks where a symbol comes from, or drops a bare technical term. If a tutoring skill such as learn also applies, use both: it decides how to teach, this one decides how to present, and it wins where the two conflict."
license: MIT
metadata:
  author: shubo-hu
  version: "0.1.0"
---

# Presenting technical explanations

Where this skill says "the author", it means the person who published it, writing as a reader of many such explanations. Those passages are experience to weigh. What the user you are working with says about how they read comes first.

## Background

The author once compared two explanations of the same material. One wrote the formulas as plain text in the chat, left the meanings of the symbols scattered around, and had almost no visual design. The other explained the symbols first, typeset the formulas properly, and kept colours consistent across figures, formulas and text. The second was far easier to follow. What had cost the most effort in the first one:

1. guessing over and over what each symbol meant, mostly in the formulas but in the figures too;
2. formulas laid out in a way that was hard to read;
3. no colour or design to guide attention.

All three are the same cost: effort spent on decoding instead of understanding. This skill aims to bring that cost as low as possible. What follows are suggestions drawn from that experience, with the reasons behind them. How to organise, draw and lay out a particular piece of material, and whether a given suggestion fits it, is yours to judge.

## Distance

Attention is spatial. The farther apart two things are that have to be read together, the harder they are to connect, and it gets much harder once they no longer fit on one screen and the reader has to scroll between them. A separate symbol table makes the reader go back and forth while reading a formula, which is especially tiring for symbols with several layers of subscripts and superscripts. Text placed far from the figure it explains does the same. So when planning a layout, it helps to think first about what the reader needs to connect, and then put those things as close together as you can.

The same applies to an illustrated explanation in a chat: putting all the figures first and all the text after them pulls each figure away from its explanation. Some apps don't show plain text written between two tool calls (seen in the Claude app on 2026-12-16; text before the first call and after the last one was unaffected), while text sent with a tool that delivers messages to the user as written does stay in place between two figures. Where that is the case, it is one way to keep an explanation beside its figure.

## Familiarity

In a field the reader knows, one precise summary sentence is the fastest way in. In a field they don't know, an equally compact summary only makes things foggier, because the concepts inside it have nothing to stand on yet. Opening with a summary is fine either way; what changes with familiarity is how it is written. For a reader at home in the field, the field's own precise wording usually takes the least effort. For one who isn't, use as few unexplained concepts as you can and say it in terms they can already hold. What you know from the conversation, and from memory if you have it, helps in judging which fields those are.

## Symbols

A reader who meets a symbol they don't know has to keep it in mind while reading on, and that is the main source of load. What tends to work is letting them see the meaning at the place where they meet the symbol, without having to look it up elsewhere (see "Distance"). Small marks that seem obvious deserve the same care, since the ones that stop people are often exactly the ones nobody explained.

Keeping notation the same throughout the explanation, and in later replies, saves the reader from matching it up again. Where it differs from what common sources use, saying once how the two correspond helps.

A reader also has to stop and work out which meaning applies whenever one visual feature carries more than one. The author was once stuck on a figure where the same shape stood for two different operations. So symbols, colours, shapes and names work best when each stands for one thing only.

## Abbreviations and new terms

An abbreviation that is defined once and then used again much later is hard to find again: the reader remembers that it was explained, but not where. Marking abbreviations and newly explained terms in the layout gives the eye something to return to.

## Laying out formulas

Some chat interfaces show LaTeX as raw source instead of rendering it (the author's did in December 2026), and there, LaTeX in the chat text makes reading harder rather than easier. If you don't know what the reader's interface does, that is worth allowing for.

The aim is a formula that can be read at a glance, where position and style carry the meaning and the reader doesn't have to parse delimiters. A plain-language meaning beside each formula helps.

## Colour and design

When colours are assigned by role, and the same assignment holds in figures, formulas, labels and text, colour becomes an index that ties the parts together: seeing the colour tells the reader which part is meant. With too many roles it stops working, so it usually pays to colour only the few that matter most and keep the rest neutral. Design can also draw attention to the core of the matter. Simplifying a diagram to bring out the point is usually worth it; saying what was simplified and where the full version is keeps the reader from taking the picture for the whole.

## Working alongside a tutoring skill

A tutoring skill (such as Anthropic's example skill learn) sets the pace of teaching, and this one covers how the material is presented. The author's choice is that tutoring wins where the two conflict. The suggestions here work within the room it leaves: once it decides to show a formula, for instance, this is where to look for how to present it.

## Accuracy

For newer or less common techniques, it is usually worth checking the original source before writing out a formula, and saying whose notation you followed. Readers build their understanding on the formula, so a wrong one often costs more than a missing one. When the user's description is vague, say what you take them to mean and why before going on, so that they can correct you early.
