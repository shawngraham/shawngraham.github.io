# Wyrm: A Guide for Researchers

Wyrm is a citation network explorer that runs in your web browser. You start from a work you know, follow what cites it and what it cites, and export what you find to your notes or reference manager.

It is useful for scoping a literature review, tracing the ancestry of an argument, finding works that a body of literature relies on, and checking a reading list for retractions.

> **Wyrm is a discovery aid, not a systematic search.** No open index is complete. A work or a citation link that does not appear may still exist.

## Contents

1. [Setting up](#1-setting-up)
2. [Searching](#2-searching)
3. [Building a graph](#3-building-a-graph)
4. [Reading the graph](#4-reading-the-graph)
5. [Finding what you have missed](#5-finding-what-you-have-missed)
6. [Retractions and corrections](#6-retractions-and-corrections)
7. [Working with Zotero](#7-working-with-zotero)
8. [Exporting](#8-exporting)
9. [A suggested workflow](#9-a-suggested-workflow)
10. [Interpreting results with care](#10-interpreting-results-with-care)
11. [Privacy and keys](#11-privacy-and-keys)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. Setting up

Open `wyrm.html` in a current browser. It needs an internet connection and has no installation step.

Open **Settings** to enter the following. All are optional, but the OpenAlex key is strongly recommended.

| Setting | Purpose |
|---|---|
| **OpenAlex API key** | Raises your daily allowance about tenfold. Free from [openalex.org/settings/api](https://openalex.org/settings/api). |
| **Semantic Scholar API key** | Reduces rate-limit errors. |
| **OpenCitations token** | Identifies your requests to OpenCitations. |
| **Zotero API key** | Needed only for [working with Zotero](#7-working-with-zotero). |
| **CORS proxy prefix** | A relay for services that browsers cannot reach directly. Leave empty to disable it. |
| **Remember these settings** | Saves settings in this browser. See [Privacy and keys](#11-privacy-and-keys) first. |

**Your graph is not saved.** Closing or reloading the page, or pressing **Reset**, discards it. Export anything you want to keep.

## 2. Searching

Type a title, author, DOI or arXiv identifier and press **Search**. A DOI or an exact title usually gives the cleanest results.

| Source | Particularly useful for |
|---|---|
| OpenAlex | Broad coverage; the main source of citation links |
| Semantic Scholar | Broad coverage and additional citation links |
| Crossref | Publisher-registered metadata |
| JSTOR (via Crossref) | Records with JSTOR DOIs |
| arXiv | Preprints |
| Europe PMC | Biomedical and life sciences |
| KC Works | Humanities repository deposits |
| Open Library | Books |
| DataCite | Datasets and repository deposits |

Below the search bar, a row of **source indicators** shows how many records each service returned. A red ✕ means that the service failed, and the reason is listed underneath. A failed source is not the same as a source with no matches, so check this row before concluding that nothing exists.

Results from different sources are merged when they share a DOI or a closely matching title. They are ordered by citation count. Books, datasets and other records without citation counts therefore tend to appear near the bottom; scroll down for them.

**↗ JSTOR Web** opens your query on jstor.org for full-text searching, which Wyrm does not do.

## 3. Building a graph

Click a search result to begin. Wyrm places it at the center and fetches works that cite it.

- **+ Add** merges another result into the current graph.
- **↻ New** discards the current graph and starts from that result.

Click any node to open its detail panel. From there you can:

- **Fetch Citing Works (Descendants):** later works that cite this one.
- **Fetch References (Ancestry):** earlier works that this one cites.
- Open the full text or catalog record, where a link is available.

### Getting more citing works

Each fetch returns only part of a heavily cited work's literature: up to 60 citing works from OpenAlex, plus what Semantic Scholar and OpenCitations return.

- Choose **Most cited first** to see established responses, or **Newest first** to see current activity. After changing the order, press **Fetch Citing Works** again. Works already in the graph remain.
- **Load more** appears when OpenAlex holds further citing works.

Reference lists are also capped: up to 40 from OpenAlex (25 when matched by DOI), 50 from Semantic Scholar and 100 from OpenCitations. A long bibliography may be incomplete.

### Removing works

Click a node, then choose at the bottom of the detail panel:

- **✕ Delete This Work** removes that node and its links.
- **✕ Delete With Neighbors** also removes every work one citation step away, whether it cites the node or is cited by it. The button shows the total, and Wyrm asks for confirmation. Similarity links do not count as a step.

Neighbors are removed even if they connect to other works in your graph, and this can include your starting work. Works further away stay, possibly unconnected.

**↶ Undo delete**, in the bar below the graph, restores deletions one at a time, most recent first. The undo history is lost when you start a new graph or reload.

A deleted work can return if you fetch it again, and it may appear under **Missing**.

## 4. Reading the graph

| Feature | Meaning |
|---|---|
| Arrow | Points from the citing work to the cited work |
| Node size | Larger for more highly cited works; starting works are largest |
| Node color | Distance from your starting work (depth) |
| ✕ with a red ring | Retracted, withdrawn, removed or under an expression of concern |
| ! with a dashed ring | Corrected |
| Small square on a node | Pinned in place |
| Dashed line | Similarity link (see below) |

Hover over a citation line to see which service reported it. Drag nodes to rearrange them, scroll to zoom, and use **⊡** to fit the graph to the window.

### Pinning nodes

Nodes float and settle on their own. To hold one where you want it:

1. Drag it into position.
2. **Double-click** it, or press **□ Pin in Place** in its detail panel.

A pinned node stays put while the rest of the graph moves around it. You can still drag it, and it stays where you drop it. Double-click again to release it, or press **Unpin all** in the bar below the graph. Pins last until you start a new graph or reload.

### Selecting works and plotting paths

- **Shift+click** a node, or turn on **✦ Select**, to add works to your export selection.
- **⌖ Plot Path…** then click a second node to select the chain of works connecting the two.
- **⌖ Path to Root** connects a work back to your starting point.
- Press **Esc** to cancel.

Wyrm looks first for a path that follows citation direction. If there is none, it may return a path that mixes directions. Check the arrows before describing a path as a line of influence.

## 5. Finding what you have missed

These tools work best once your graph holds a few dozen works with reference lists.

### Missing works

Press **Missing** to list works that two or more items in your graph cite but that are not yet in it. The number beside each entry shows how many cite it. Up to 25 are listed. Press **+ Add** to bring one into the graph.

The panel states how many of your works have reference lists. If that figure is low, treat the counts as a partial view.

A high count often points to a shared foundation: a theoretical text, a method, or a primary study. It can also be a standard citation that tells you little about your question. Read before you conclude.

### Similarity links

Press **Similarity** to draw dashed lines between works that are related without necessarily citing one another:

- **Shared references:** the two cite at least three of the same works.
- **Co-citation:** at least two works in your graph cite both.

Hover over a line to see the counts. Only the strongest links are shown. Clusters can suggest schools of thought or parallel conversations. These lines are not citations, and they do not affect paths or exports.

## 6. Retractions and corrections

Wyrm checks works for notices using OpenAlex and Crossref, including Retraction Watch data supplied through Crossref. Flags appear in search results, on graph nodes, in the detail panel and in exports. Where a notice has a DOI, the detail panel links to it.

- Checks run in the background, so flags may appear a moment after the works do.
- Works without a DOI may not be checked.
- **No flag does not guarantee that a work is sound.** Confirm at the publisher's page before relying on an important source.

A retracted work can still belong in your research, for example in a study of how a claim spread. Cite it as retracted.

## 7. Working with Zotero

Wyrm connects to your library at zotero.org, so sync your desktop library first.

1. [Create an API key](https://www.zotero.org/settings/keys). Grant write access only if you plan to send items from Wyrm.
2. Open **Settings** and paste the key.
3. Press **Zotero**, and add a group ID if you want a group library.
4. Press **Connect & Compare Library**.

You can then:

- **See what you already have.** Held works are marked **In Zotero**. Matching uses DOI or title, so check near-matches. Reconnect to refresh after changing your library.
- **Start from a collection.** Choose one and press **Import Collection as Seeds**. Up to 100 items are imported. Items matched by DOI gain citation data.
- **Send works back.** **Send Selection (or Graph) to Zotero** creates items for works not already held. If you chose a collection, they go into it. Wyrm asks for confirmation first.

For your first export, send a few items to an empty collection and check the fields. Metadata from open indexes can contain errors.

## 8. Exporting

Press **↓ Export**, choose your selection or the entire graph, and add any extra tags.

| Format | Use it for |
|---|---|
| **Obsidian note cards (.zip)** | One Markdown note per work, with links between connected works and headings for your reading notes |
| **BibTeX (.bib)** | Reference managers and LaTeX; includes network information |
| **Combined note cards (.md)** | A single document for reading or sharing |
| **Graph CSVs** | Analysis in a spreadsheet, R, Python or Gephi. Nodes include notices; edges include the reporting service |

The detail panel also exports a single note card or BibTeX entry.

Citation keys such as `@Smith-2019` are generated for each export. When two works share an author and year, suffixes depend on what is being exported. Check keys before mixing files from different exports.

## 9. A suggested workflow

1. Search for one work you know to be central.
2. Fetch its citing works, once by citation count and once by newest.
3. Add two or three more anchor works with **+ Add**.
4. Fetch references for the most relevant nodes.
5. Run **Missing**, read the abstracts, and add what belongs.
6. Turn on **Similarity** and look for clusters, and for works that connect them.
7. Compare against your Zotero library.
8. Select the works you intend to read and export them.
9. Record your search terms, the date and the works you started from. The indexes change, so the same steps may later give different results.

## 10. Interpreting results with care

- **Citation counts measure attention, not quality or agreement.** A work may be cited in order to dispute it.
- **Coverage is uneven.** Older scholarship, books, non-English work and parts of the humanities are often under-represented in citation data.
- **"No citation data" does not mean "never cited."** The source does not supply the information.
- **Merging can be wrong.** Distinct works with the same title, such as a book and its review, may be combined. A preprint and its published version may also appear as one.
- **Sources disagree.** Where counts differ, Wyrm shows the highest.
- **Verify before citing.** Check titles, authors, dates and page numbers against the work itself.

## 11. Privacy and keys

- Your search terms and the identifiers of works you explore are sent to the services listed above.
- If a CORS proxy is set, its operator can see the requests sent through it, including some searches.
- Your OpenAlex, OpenCitations and Zotero keys are not sent through the proxy.
- **Remember these settings** stores keys unencrypted in the browser. Do not use it on a shared computer.

If your research topic is sensitive, consider these points before searching.

## 12. Troubleshooting

| Problem | What to try |
|---|---|
| "Rate or budget limit (429)" | Add an API key, wait, or search less often. OpenAlex allowances reset daily. |
| arXiv or another source shows ✕ | Check the proxy setting. Public proxies may refuse requests from some sites. |
| Few or no citing works | Try a record with a DOI. Books and deposits often lack citation data. |
| **Missing** lists nothing | Add more works or fetch more references, then run it again. |
| Zotero refuses access | Check the key's permissions and the group ID. |
| Graph is crowded | Zoom with the controls, select a path, and export the selection only. |
