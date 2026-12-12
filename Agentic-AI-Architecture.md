# Agentic AI Architecture

The Rational Advisor is more than a chat window wired to a language model. It has three kinds
of *tools* — capabilities the model can invoke mid-conversation — and each one exists to stop
the model from guessing:

1. **Lessons** — it reads the actual course material before explaining a concept.
2. **Calculators** — it runs the same verified formulas as the calculator pages instead of
   doing arithmetic in its head.
3. **Web search** — when a question goes beyond the lessons, it searches the live web and
   reads pages, with a fallback provider if the primary one is unavailable.

Tool calls are visible in the chat as small pills, so you can always tell which kind of
grounding an answer used.

## 1. How lessons are integrated

The Advisor does not memorise the lessons, and it does not receive all of them up front. At
build time, the app creates a **lesson index** — effectively a table of contents listing the
lessons by title and one-line summary. That index is part of the Advisor's context from the
first message, so the model knows what exists but only loads the text it needs.

When you ask something conceptual ("why does muscle weigh the same as fat?"), the model picks
the matching lesson from the contents and retrieves its full text. It then answers from that
text. If the chosen lesson cannot be found, the Advisor tries another relevant lesson —
which keeps answers grounded in the course rather than in a guess.

```mermaid
flowchart TD
    Q["You ask a conceptual question"] --> TOC["Advisor checks the<br/>lesson contents"]
    TOC --> Pick{"Relevant lesson<br/>in the contents?"}
    Pick -->|Yes| Fetch["Read-lesson tool<br/>returns the full text"]
    Pick -->|No| Answer["Answer from general<br/>knowledge, no citation"]
    Fetch --> Grounded["Answer grounded<br/>in the lesson text"]
    Fetch -.->|"lesson not found"| TOC
```

The practical effect: explanations track the course. If a lesson corrects a common myth, the
Advisor corrects it the same way, in the same terms, because it read the same page you did.

## 2. How calculators are integrated as tools

Language models are notoriously unreliable at arithmetic done "in their head" — numbers come
back plausible-looking and wrong. So the Advisor is forbidden from calculating nutrition maths
itself. Instead, the site's calculators are also exposed to the model as tools, built on
exactly the same calculation cores as the web pages.

Each tool takes typed, validated inputs. When you give the Advisor your numbers in chat, it
may still need a clarifying round-trip before it has everything the tool requires — that
pause is the validation working as intended. Once it calls the tool, the shared core
validates the inputs, applies the same safety limits as the web calculator, and returns a
structured result. Safety-limit cases come back as *not valid, with an explanation*, never
as a number to argue with; other out-of-range input is rejected by validation before it can
produce a result. The model then explains the result in plain language.

Because the web calculator and the chat tool literally run the same code, the underlying
number in chat and on the calculator page agree — there is one source of truth, in two
places.

```mermaid
flowchart TD
    Q["You ask a numbers question"] --> Need{"All inputs<br/>available?"}
    Need -->|"Missing something"| Ask["Advisor asks a<br/>clarifying question"]
    Ask --> Q
    Need -->|Yes| Call["Calculator tool called<br/>with validated inputs"]
    Call --> Core["Shared calculation core<br/>(same as the web page)"]
    Core --> Safe{"Within<br/>safety limits?"}
    Safe -->|"No"| Refuse["Returns 'not valid'<br/>with an explanation"]
    Safe -->|Yes| Result["Structured numeric<br/>result returned"]
    Result --> Explain["Advisor explains<br/>the number in plain language"]
    Refuse --> Explain
```

Calculators can also be used together in one conversation: when one calculation's output is
another's input, the Advisor can run them in sequence — the same order you would click
through on the site.

## 3. Web search tool deep dive

Some questions outrun the lessons: a new study, a specific food's composition, a guideline
that changed. For those, the Advisor has two web capabilities — **search** (find relevant
pages for a query) and **fetch page** (read one page's content). Both are served by
[Exa](https://exa.ai/) as the primary provider.

### Why Exa, and why a fallback?

Exa is built for programmatic search: instead of a human-facing results page, it returns
structured matches with page content, which suits an agent that needs to read sources rather
than skim headlines. But any single provider can be unavailable at the worst moment — rate
limits, outages, exhausted credits. So the search tool is wrapped in a **primary provider
with a backup**: Exa serves first, and if Exa cannot serve the request, the same request is
automatically tried once with the backup provider, [DeepSeek](https://www.deepseek.com/)
search. If the backup also cannot serve it, the Advisor explains that web search is
unavailable rather than inventing sources.

The switching logic lives in the server tool layer, not in the model — the Advisor never
decides to switch providers; the plumbing handles it deterministically.

```mermaid
flowchart TD
    Req["Advisor needs web search<br/>or a page fetch"] --> Exa["Exa (primary)"]
    Exa --> Ok{"Result?"}
    Ok -->|Success| Use["Results returned<br/>to the Advisor"]
    Ok -->|"Primary provider<br/>unavailable"| DeepSeek["DeepSeek search<br/>(backup, tried once)"]
    DeepSeek --> Ok2{"Result?"}
    Ok2 -->|Success| Use
    Ok2 -->|Failure| Fail2["Search unavailable<br/>explained honestly"]
    Use --> Answer["Advisor answers,<br/>citing what it read"]
    Fail2 --> Answer
```

## See also

- [Backend Architecture](Backend-Architecture) — where these tools run
- [Frontend Architecture](Frontend-Architecture) — the calculator pages behind the tools
- [Report Scanning Functionality](Report-Scanning-Functionality) — the Advisor's non-chat sibling
