# Project Prospero | Programmable Persona Synthesis

> Use a computationally expensive intelligence during development to discover an extremely inexpensive way of expressing intelligence during execution.

Founding discussion, December 31, 2026 · Jeremiah Ratican (Jay) · Research proposal

## Start here in a new conversation

Read this page before choosing a model or building a controller. The first application is [Frankenstein Village](#frankenstein-village). The independent [Pretorius experiment](#pretorius-as-a-single-character) asks a different hardware question. The [brainstorming section](#brainstorming) records alternatives worth testing. No Prospero implementation, successful steering result, hardware minimum or benchmark is claimed here.

Jay's enduring objective is to make believable characters run across the widest practical range of hardware. The unknown is the smallest **complete system** that can sustain the experience. A more capable shared model may justify its cost if each additional inhabitant is inexpensive. A standalone character can make a different trade. Preserve both possibilities.

The next research session should run an existing conversational model unchanged, save real multi-turn transcripts and establish where it loses the thread. Compare the same model with a compact character prompt and selected memories before adding activation steering. Publish the exact setup, failures and results here. Keep this document as the founding record and link subsequent evidence from it.

## What prompted Prospero

Carnegie Mellon's [Latent Space Programming](https://latent-space-programming.github.io/) by Shantanu Jaiswal, Anurag Bagchi, Martial Hebert and Deepak Pathak appeared December 29, 2026. At the founding discussion the project page still described the full paper as forthcoming. Recheck the paper and implementation when available.

In the reported workflow a frontier model writes code to inspect and change another model's intermediate representations, executes it, examines the outcome and revises the program. Target weights stay fixed. Their demonstrations include video, images, audio, robotics and biological structures. In video, a program can alter camera movement, steer attention around lighting or repair a local error while preserving other details. The analogy for dialogue is selective intervention. Can we change how a speaker handles embarrassment while preserving what they know, whom they trust and which question they owe an answer to?

The transfer is uncertain. A diffusion model can revisit a developing image. An autoregressive speaker has already committed to the words a player has heard. A useful dialogue intervention must work at the appropriate point during decoding or pay the cost of generating and checking alternatives.

[Anthropic's Persona Vectors](https://www.anthropic.com/research/persona-vectors) provides a closer language precedent. Contrast activations from examples exhibiting opposing behaviors, extract a direction and test whether intervening along it changes behavior. This supports experiments with particular traits. A whole character, consistent over time, is a larger claim.

[PersonaSteer](https://aclanthology.org/2026.findings-emnlp.1270/) explores learned, dynamic activation steering for multi-turn personalization. Its focus on adapting to a user's preferences differs from keeping a fictional speaker recognizable across many users. A learned side model also has training and runtime costs. Treat these sources as separate precedents. Their combination is the Prospero hypothesis.

## Can we compile a persona?

During development, give a capable model access to an inspectable frozen language model, authored dialogue, character history, contradictory examples and conversational tests. Have it propose interventions, inspect actual exchanges, revise code and discard changes that damage unrelated abilities. Keep development scenarios separate from final evaluation. Prefer working upstream implementations and reproduce their behavior before adapting them.

The proposed export contains model-specific directions, layer choices, strengths and rules for when to apply or withdraw them. Record the checkpoint, tokenizer, precision and inference backend alongside it. A model swap or quantization change requires revalidation. The deployment test is to disconnect the frontier model, restart locally and see whether the exported program still works on unfamiliar conversations.

At runtime the simulation supplies events and durable facts. Character memory supplies the speaker's perspective. A compact controller can turn changing conditions into temporary adjustments around a stable disposition. The language model supplies the utterance. Only validated events should change the simulation. A convincing claim to have handed over a key cannot itself move the key.

For scale, one 1,024-element FP16 vector occupies 2 KiB. Thirty-two independent vectors at one layer occupy 64 KiB. Distinct copies across eight layers would occupy 512 KiB. These are arithmetic examples. They exclude runtime code, model weights, caches, retrieval, authored content and inference work. A shared library of directions with per-resident coefficients could further reduce duplication if the directions transfer between characters.

## Frankenstein Village

The design target is a persistent, cozy Gothic community of roughly 30 to 50 residents. A player might investigate a supernatural mystery or simply build friendships through ordinary work. A resident should remain interesting in either game. Explore one conversational model serving many identities while inexpensive simulation continues between encounters.

### What belongs to a resident

Give each resident a small personal collection of consequential memories, family ties, work routines, goals, obligations and secrets. Store what happened separately from what this person witnessed, heard secondhand, inferred or got wrong. Preserve the source, date, confidence and disclosure conditions. A rumor can travel without granting every listener the original witness's certainty.

An authored collection can include favorite stories, quest fragments, private jokes, personal analogies, trade vocabulary, characteristic sentence rhythms, evasions and subjects the resident avoids. Preserve exact wording where a clue depends on it. Elsewhere, let a resident shorten a story, tell a familiar version or draw a different lesson from it. Select material by the current exchange, who is listening, what is accessible and what has already been told. Keep a small active selection in context.

People repeat themselves. A familiar story can establish continuity, especially when a friend knows the ending. Track the story identity, listener, last telling and what changed. After an interruption, resume at the unfinished point. When the listener says “You told me that,” let the speaker skip ahead, acknowledge the habit or explain why it matters today. Measure accidental looping separately from recognizable callbacks.

### Lightweight relationships and older game techniques

Try a sparse, directional relationship record for pairs with meaningful contact. Familiarity, trust and an outstanding favor can change independently. Keep a reference to the event that explains a consequential change. A shopkeeper may know the player well, dislike their gossip and still owe them a favor. The player's standing with the shopkeeper's sister can differ.

Borrow the economy of scheduled NPC routines, event flags, topic prerequisites, conditional dialogue, social simulation and reusable authored scenes. Explore Animal Crossing-style recurring encounters, Star Wars Galaxies-style occupational interdependence and adv3Lite-style topic reachability. These are design references. Verify specific implementations before importing them. Keep the underlying mechanisms reusable across occupations and characters.

Background residents advance on schedules and relevant events. Wake a more expensive conversation when someone engages them. A rumor crosses a relationship through an encounter. A shop closes because its owner went home. Neither event inherently requires generated prose. Keep sessions and activation changes isolated when switching speakers, including during batching.

### A sample encounter to test

Imagine a laundress who once ruined a wedding veil and tells the story whenever someone insists a stain will never come out. A returning player already knows the punch line. Today the laundress stops halfway through because a distinctive stitch on the veil also appears on a stranger's cuff.

A trusted friend may hear whose wedding it was. A stranger may get a joke about soap. A neighbor who heard the account secondhand may confidently misidentify the groom. If the player interrupts to ask about the price of washing a coat, the laundress should answer and be able to return to the stitch. If the player asks the neighbor about a private detail, it must remain unavailable until it travels through play.

This invented scene is a test fixture, outside established village canon. It combines repetition, recognition, interruption, asymmetric knowledge, quest access and ordinary village life. Run the same scene without the mystery. The conversation should still be worth having.

## Pretorius as a single character

Start with his authored voice, historical material and established experiences. Separate those assets from earlier response selectors that repeated themselves. MINIMUS could supply changing conditions. A challenge to his competence might increase defensiveness, genuine curiosity might invite enthusiasm, and realizing he has offended a respected colleague might prompt repair. Test whether he can recover when the situation changes.

These authored examples illustrate four readings of one unsuccessful experiment. They are illustrative targets, never generated evidence.

**Neutral.** “The experiment was unsuccessful. I shall have to repeat it.”

**Defensive.** “Unsuccessful? I should hardly call the elimination of three erroneous hypotheses a failure.”

**Privately discouraged.** “I had rather hoped that this time... Well. Tomorrow, perhaps.”

**Excited by an unexpected discovery.** “A failure, certainly! But have you considered what an extraordinary failure it was?”

Ask him what failed, correct one detail, interrupt him and return to the question. A recognizable voice earns little if he invents the result or loses the question. Test his ability to understand and use information separately from the believability of his delivery.

## Brainstorming

### Share the model, vary the character

Compare a plain prompt plus retrieved stories with a shared bank of traits and individual coefficients. Then try a small character-specific adjustment only for residents whose voices still converge. Swap two residents' speaking styles while keeping their memories fixed. Can a listener hear the swap without either resident suddenly knowing the other's secrets?

### Let game logic choose what can be said

Use relationship history and topic reachability to select an eligible story beat. Compare delivering it verbatim, generating around a fixed clue and freely retelling it from structured facts. Measure clue accuracy, naturalness and cost. A generic resident with no quest should also handle mundane talk. A simpler authored approach can win on particularly sensitive lines.

### Steer conversation independently of identity

Try GLOSSATOM's compact conversational state as input to a controller. Test unfinished thoughts, repair, implied meaning, appropriate curiosity, initiative, interruptions and topic resumption. Infer conditions from ordinary exchanges. Compare identical words in different histories. Use Conversational Commons to test a generic speaker before adding character-specific material. A state can correctly detect trouble while the speaker still responds badly.

Compare constant steering with brief interventions at turn boundaries, then a learned PersonaSteer-like controller and a frontier-authored program. Look for interfering traits, excessive intensity and failure to return to baseline. Test whether cheap rules perform just as well. Keep only components that earn their cost.

### Other applications

For Kiki, investigate continuity of voice across surfaces while current commitments and private information remain under explicit application control. For Galatea and Calibos, test whether a stable disposition can coexist with changing interests, relationships and long-term experiences. For Pretorius, investigate whether a larger dedicated speaker improves sustained conversation enough to justify its footprint. For the village, several characters could use that same class of speaker through a queue. Simultaneous conversations may change the answer.

## Finding the hardware floor

Treat 135M parameters as an ambitious first probe. For Pretorius, move to approximately 500M, 1B, 1.5B or higher when smaller candidates fail to sustain conversation. For the village, test whether 135M can serve the community, then compare about 500M and 1.5B as practical candidates. A standalone Pretorius could outgrow the smallest model and still use a smaller one than the village. Neither deployment dictates the other's choice.

Jay has observed conversational difficulty at lower settings in prior work. That motivates the experiment without establishing a universal minimum. Model family, instruction tuning, quantization, context and backend can change the outcome. Revisit smaller candidates as models improve. Optimize other components even if language competence requires a larger model.

For a standalone character, measure the entire running application. For the village, distinguish shared model and engine memory, persistent bytes per resident, active context and KV cache per session, and temporary inference allocations. Measure idle simulation with 1, 10, 30 and 50 residents, then vary simultaneous conversations independently. A village with fifty residents and one active speaker is a different workload from fifty concurrent speakers.

Record hardware, peak RAM and VRAM, storage, cold start, time to first token, full response latency, throughput and queue delays. Report development cost separately. Run repeated trials on the same hardware with matched generation budgets. Include the cost of any model kept resident for retrieval or evaluation.

## First experiment and decision rule

Capture an unchanged baseline and a strong prompt-only comparison. Add selected memory and authored material. Hold that information constant when comparing static vectors, dynamic steering and an exported latent program. Remove individual components to see what each contributes. Include a shuffled or unrelated direction as a control. Test on unseen speakers, topics and histories after freezing the candidate.

Save complete transcripts including failures, prompts, seeds, intervention settings, source revisions and resource measurements. Blind reviewers to the condition. Rate conversational relevance, follow-up comprehension, repair and naturalness separately from voice recognition, factual continuity and relationship consistency. Check private knowledge leakage, repeated openings, story loops and invented quest progress. Repeat after restart and after alternating speakers.

Before comparing outcomes, agree on acceptable quality and latency for each deployment. Reject a candidate that leaks protected story facts or changes quest state without authorization. Among candidates meeting the experience target, prefer the lowest measured total cost on the intended hardware. If ordinary prompting and retrieval match steering, preserve that result. If none qualifies, document the first failed exchange and the next capability to test.

The research question remains open. How little computation can sustain a believable individual, and how does that answer change when an entire community shares the expensive part?
