# WD001 — Review

**Review date:** 8 December 2026  
**Submission location:** `submissions/WD001/README.md`  
**Status:** Corrections requested

## Overall assessment

You have a sound introductory understanding of the Internet, the Web, frontend/backend development, and the difference between websites and webpages. Your answer is written in your own words and you attempted to connect the ideas to real websites.

The main weakness is precision. In particular, the explanation of how a website loads goes beyond this challenge's intended level and contains a few inaccuracies. The definitions of static and dynamic websites also need refinement.

This is a focused correction, not a restart. Keep your original work and make a revised version after addressing the points below.

## What works well

- **Internet vs Web:** You correctly identify the Web as one service that operates over the Internet, rather than treating the two as identical.
- **Website vs webpage:** You understand that a website contains multiple related webpages and that a webpage is one individual page.
- **Frontend vs backend:** Your distinction between the user-facing/client side and server-side logic is broadly correct.
- **Examples:** An online shop, portfolio, university portal, and booking service are useful examples for discussing different website needs.
- **Business reasoning:** You recognise that a business mainly publishing information may need less interactivity than one accepting bookings or orders.

## Issues to address

### 1. Internet and Web examples

Your examples—email and online gaming—are valid Internet services, but explain them carefully. Email can be exchanged using email protocols such as SMTP and IMAP without using the Web. Online games can communicate through dedicated game clients and game servers. Both services can also have web-based versions, so the distinction is about the service and communication method, not simply whether a browser can ever be involved.

### 2. Website definition

Replace “under the same URL” with a more accurate explanation. A website is a collection of related webpages and other resources, usually organised under a common domain. A URL identifies a particular resource or location; a website can contain many URLs.

### 3. Website-loading explanation

You correctly recognise several technologies involved, but this level of detail was outside the scope of WD001. You also need to correct these points:

- The browser does not normally “seek the DNS” as if DNS were a website. It uses DNS resolution to find an IP address associated with the domain.
- TLS helps establish a secure connection and authenticate the server using its certificate; avoid describing it merely as “verifying the SSL/TLS certificates.”
- The server does not initiate a separate packet-transmission process after sending an HTTP response. The response data travels across the network in packets.
- A browser does more than parse HTML, then apply CSS, then run JavaScript in one simple, strictly sequential sequence. HTML and CSS are parsed into structures used for rendering; JavaScript can also affect the document and rendering process.
- Your “main participants” list is too short. At this level, identify the user, browser/client, network/Internet, and web server. DNS can be mentioned as a supporting service.

For your correction, give a concise high-level account: the browser requests a resource from a server, the server responds, and the browser processes the returned files to display the page. Save the detailed DNS, TCP, TLS and HTTP mechanics for the later challenges.

### 4. Frontend/backend cooperation

Your definitions are broadly right, but “the backend allows the order process to take place” is too vague. Explain the exchange. For example, the frontend collects the customer's order and sends it to the backend; the backend checks product availability, calculates or validates the order, processes the relevant operation, stores the order, and sends a result that the frontend displays.

Also make your responsibility examples concrete. “Client-side coding” and “server-side logic” name broad categories rather than specific tasks.

### 5. Static vs dynamic websites

This is the most important conceptual correction.

- A **static website** serves pre-prepared files as they are stored. The same page content is generally delivered to visitors, although browser-side JavaScript can still add interactions.
- A **dynamic website** generates or changes content in response to data, user actions, account state, or other conditions. This can involve server-side generation, client-side updates, or both.

A website is not dynamic merely because it has links, several pages, or navigation. A static page can contain links and client-side interactions. A modern website can also combine static and dynamic parts.

Your examples are plausible, but qualify them: a blog can be static or dynamic depending on how it is built; an online shop commonly has dynamic features such as inventory, carts, accounts and order data.

### 6. Applying the ideas to W3Schools

Choosing a topic or navigating to a different tutorial does not, by itself, prove that the website is dynamically generated. A link can simply take a visitor to another pre-prepared page.

Improve this section by separating:
- what you can directly observe (navigation, search, interactive examples, account-related features if you have used them);
- what those observations suggest;
- what you cannot know without examining the implementation.

It is acceptable to conclude that a site combines mostly content-focused pages with interactive features. Do not claim certainty about its internal architecture based only on what the visitor sees.

## Required corrections

- [ ] Refine the definition of a website and distinguish a domain from a URL.
- [ ] Rewrite the website journey at a high level and correct the role of the server and network.
- [ ] Give three concrete frontend responsibilities and three concrete backend responsibilities.
- [ ] Explain the frontend/backend exchange in an online-shop order with a specific example.
- [ ] Rewrite static vs dynamic definitions and qualify the examples.
- [ ] Strengthen the W3Schools analysis by distinguishing observation from assumptions.

## Understanding check

Before marking WD001 complete, make sure you can explain these without reading your notes:

1. Can an interactive website still be static? Why?
2. Is every page on a dynamic website generated from scratch for every visitor?
3. Why is a URL not the same thing as a website's domain?
4. What information might the frontend send to the backend when a customer places an order?
5. Why does clicking a link to another page not prove that the destination page is dynamically generated?

## Further practice

Draw a simple two-column diagram showing what happens in an online-shop interaction: **browser/frontend** on one side and **server/backend** on the other. Show one request and one response in your own words.

## Final outcome

WD001 is **not yet complete**. The foundational understanding is visible, but the required corrections above must be addressed. Once you commit the revised briefing, notify me with **WD001 corrections submitted** for a final check.

No reflection file is required. The completed briefing is the submission deliverable.
