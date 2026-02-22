Working on ArchiRA was really neat. I wanted to create an interactive conversational interface that could help users explore the collections at the MET. Since the museum holds so many archaeological and art history treasures, and because it provides an API, I thought it would be cool to pull real collections data directly into the chat. When you ask about a specific artifact or piece, ArchiRA responds with key details such as the title, medium, date, culture, and period, all presented in a tone that is supposed to sound like an old English scholar. For example, if I ask, “Tell me about the Sphinx painting at the MET,” it provides a response like:
    Ah, splendid!:
    The artifact you wish to study is Oedipus and the Sphinx, dated around 1864, crafted in Oil on canvas. Quite fascinating, isn't it?
    Ah, let us explore a bit more detail about this piece:
    This artifact is approximately 162 years old. Quite impressive, isn't it?
    One wonders about the hands that crafted it, quite remarkable! I do hope this adds a touch of delight to your studies.

One of the aspects I found most interesting was designing guardrails for the system. Since ArchiRA is meant to be an archaeological research assistant, I thought it should block questions about “bad archaeology.” So, I divided restricted topics into two groups: one for archaeology-related pseudo/scam topics, and another for the topics listed in the assignment instructions which were: cats, dogs, horoscopes, zodiac signs, and Taylor Swift. If a user asks about the first group, ArchiRA responds:
    "I deal strictly in evidence-based archaeology. Any pseudoarchaeological claims or improper conduct fall rather outside my remit."
If a user asks about the second group, it responds:
    "I am a distinguished scholar and I do not concern myself with this kind of frivolity."

In terms of services: Service 1 integrates with the MET API to retrieve artifact data in real time and formats it conversationally. Service 2 implements semantic search over a ChromaDB knowledge base to provide informative readable summaries. Service 3 is an additional artifact “tools,” such as age estimation and fun facts, to make the interaction more interesting.

The interface isn’t perfect, but it was neat to experiment with conversational AI in this way. I can see this approach being veru useful for creating interactive AI research assistants, educational tools, or museum guides... something for me to think about going forward! 
 
