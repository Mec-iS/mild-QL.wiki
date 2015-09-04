ariutta:
Hi @Mec-iS, great comments on [issue]( https://github.com/timothycrosley/hug/issues/32)!

Re: "completely independent from which client is going to hit it", I agree, as long as it's possible to achieve these three things:
1) Code completion engine to support something like GraphiQL
2) Provide API typing to support code validation for API clients. The clients can be written in Python, TypeScript/JavaScript, Java, etc.
3) (Optional) API documentation generation

My concern with Hydra is 1) it hasn't achieved large-scale success after being available for a long time and 2) it might be too verbose.
Compare this (Hydra):

```json
Compare this (Hydra):
     {
            "@id": "vocab:User",
            "@type": "hydra:Class",
            "subClassOf": null,
            "label": "User",
            "description": "A User represents a person registered in the system.",
            "supportedProperty": [
                {
                    "property": {
                        "@id": "vocab:User/name",
                        "@type": "rdf:Property",
                        "label": "name",
                        "description": "The user's full name",
                        "domain": "vocab:User",
                        "range": "http://www.w3.org/2001/XMLSchema#string",
                        "supportedOperation": []
                    },
                    "hydra:title": "name",
                    "hydra:description": "The user's full name",
                    "required": null,
                    "readonly": false,
                    "writeonly": false
                },
                {
                    "property": {
                        "@id": "vocab:User/email",
                        "@type": "rdf:Property",
                        "label": "email",
                        "description": "The user's email address",
                        "domain": "vocab:User",
                        "range": "http://www.w3.org/2001/XMLSchema#string",
                        "supportedOperation": []
                    },
                    "hydra:title": "email",
                    "hydra:description": "The user's email address",
                    "required": null,
                    "readonly": false,
                    "writeonly": false
                },
                {
                    "property": {
                        "@id": "vocab:User/password",
                        "@type": "rdf:Property",
                        "label": "password",
                        "description": "The user's password",
                        "domain": "vocab:User",
                        "range": "http://www.w3.org/2001/XMLSchema#string",
                        "supportedOperation": []
                    },
                    "hydra:title": "password",
                    "hydra:description": "The user's password",
                    "required": null,
                    "readonly": false,
                    "writeonly": true
                },
                {
                    "property": {
                        "@id": "vocab:User/raisedIssues",
                        "@type": "hydra:Link",
                        "label": "raised_issues",
                        "description": "The issues raised by this user",
                        "domain": "vocab:User",
                        "range": "http://www.w3.org/ns/hydra/core#Collection",
                        "supportedOperation": [
                            {
                                "@id": "_:user_raised_issues_retrieve",
                                "@type": "hydra:Operation",
                                "method": "GET",
                                "label": "Retrieves the issues raised by a User entity",
                                "description": null,
                                "expects": null,
                                "returns": "http://www.w3.org/ns/hydra/core#Collection",
                                "statusCodes": [
                                    {
                                        "code": 404,
                                        "description": "If the User entity wasn't found."
                                    }
                                ]
                            }
                        ]
                    },
                    "hydra:title": "raised_issues",
                    "hydra:description": "The issues raised by this user",
                    "required": null,
                    "readonly": true,
                    "writeonly": false
                }
            ]
        }
```

vs. describing the User with a TypeScript interface:

```json
interface User
{
    name?: string;
    email?: string;
    password?: string;
    raisedIssues?: string;
}
```

Granted, this isn't a 1-to-1 comparison, because the TypeScript interface is missing many data items from the Hydra example, such as description, readonly, writeonly and the semantics of the Hydra:Link for raisedIssues. Plus, I didn't include supportedOperation for either one.

The JsDoc format can support description and @id (via @link), unlike the TS interface:

```typescript
/* @typedef User
 * @param {string} [name] {@link vocab:User/name} The user's full name
 * @param {string} [email] {@link vocab:User/email} The user's email address
 * @param {string} [password] {@link vocab:User/password} The user's password
 * @param {hydra:Link} [raisedIssues] {@link vocab:User/raisedIssues} The issues raised by this user
 */
```

The key thing is for this to be easy to use. JavaDoc/JsDoc style comments have achieved widespread use, because they're pretty easy. If creating a Hydra schema is easy enough, developers will use it. But I'm concerned the demo is too verbose and thus too hard for developers to generate. I also don't understand why there seems to be duplication between hydra:title and label as well as between hydra:description and description:
```
"hydra:title": "raised_issues",
"hydra:description": "The issues raised by this user",
```
and
```
"label": "raised_issues",
"description": "The issues raised by this user",
```
Do you think the demo Hydra schema is simple enough that developers would create something like that on their own?

@Mec-iS:
@ariutta Thanks for your interest.
Can you explain more what is in practice your point 1)? I mean what implies in terms of headers, content; what is needed by a server to support GraphiQL?
My concern with Hydra is 1) it hasn't achieved large-scale success after being available for a long time and 2) it might be too verbose
Yeah that's true, that's why hug could be important for the Hydra community. Hydra let the linking (in the sense of LD) to happen because describes the data with full metadata, based on a RDF vocabulary. So probably is the only way to let some kind of compliance with past and present LD repositories.
vs. describing the User with a TypeScript interface:
Yeah, but this representation doesn't explain in any way what is a 'name' or an 'email' or a password, not in the sense of the inner working of the API and neither referred to external vocabularies (like schema.org or dublin core). The endpoint would not be at all self-describing; and any automatic (smart) client would never understand what's going on and won't be able to understand and link the data to any other thing in the Web.
Do you think the demo Hydra schema is simple enough that developers would create something like that on their own?
For sure they would need some experience with Hydra to use it. We can implement a function that automatically print it out based on the "@hug" functions defined by the user in the code. A simple metadata engine to "translate" from the hug framework to a Hydra ApiDocumentation file: the user define the class for the endpoint, some flags and some methods. It won't be straightforward for all the users for sure, but who works with hypermedia could take a lot of advantage from it. I can contact the Hydra and Triple Pattern Fragments creators to ask for help.
Hydra is designed for fully HATEOS hypermedia REST. I am developing this kind of API as an opensource project; I am trying to write an ApiDocumentation for the three endpoints there. It would be nice to have your impression about possible implementation of GraphiQL (you can contact me at tunedconsultingATgmail.com).
Because of this "metadata characteristic" of Hydra it can after be used to generate automatically 'easier' APIs definition as the one you described. In this sense Hydra is a level of abstraction above, not precisely a competitor of the tools you suggested but a kind of "generalization tool" that let the API to be machine-readable (smart clients).
For example, with Hydra, a client can ask your API: "is the /something url supporting POST method?" and adapt its behaviour (and consequently the behaviour of the user that it's using it) to the response.
The only real problem I see with Hydra is that it is not yet defined how to handle hydra:Collection and pagination. I mean there is no universal and defined way to define pagination.

Starting with designing a good Link header implementation could be fine.
I don't think I get in your initial post:
What if this client did exist in the form of code completion and validation engines for multiple languages?

@ariutta:
My concern with Hydra is 1) it hasn't achieved large-scale success after being available for a long time and 2) it might be too verbose
Re: 1) code completion -- I was originally thinking of creating a competitor to GraphiQL. But to support GraphiQL directly, we would need to generate GraphQL schemas for h.u.g. servers. Each schema would include queries with their associated fields and the type and description of each field (see [graphql_4.js](https://medium.com/@clayallsopp/your-first-graphql-server-3c766ab4f0a2)) as well as  mutations (see graphql_5.js from the same tutorial). The tutorial also gives an example of the type of request you'd need to make to do server introspection.

Re: the relationship between Hydra and GraphQL/Falcor/h.u.g.: that's a really cool idea to think of Hydra as a different layer that can support other layers like GraphQL and Falcor (and maybe even others like Swagger and RAML) via middleware. And then we could use projects like h.u.g. to make it easier for developers to create Hydra servers.

Re: your project: I love hypermedia APIs like that! Exploring an API is so much better than reading documentation. I would like to be able to explore that API directly from my coding environment (vim, Sublime, Atom, etc.). That's what I was talking about in my initial post -- integrating an API explorer into coding environments so it's easier to write code that accesses an API and also to see when the code is incorrect (especially when it's incorrect because the code expects data of a different shape or type than what the API returns).

It's a big subject, and many other initiatives (like SOAP) have really gotten lost trying to tackle it. The key thing would be to keep it simple, pretty and fun. The first demo (MVP) could be just an API explorer for an online code editor for JavaScript, possibly with an initial focus on just reading data (just `GET`).

# ... missing content from gitter chat ...

@ariutta:
> Actually, I had thought HUG was important because it had typing, which would make it easier to build a HYDRA server. If we're not using HUG, that opens up some other possibilities. Which of these makes more sense to you for getting the following data:

```json
{
  "@id": "http://example.org/users/1",
  "givenName": "Jane",
  "familyName": "Doe",
  "orders": [
    {
      "@id": "http://example.org/orders/27845",
      "description": "Chicken salad",
      "price": "$10"
    },
    {
      "@id": "http://example.org/orders/84651",
      "description": "Pepperoni pizza",
      "price": "$15"
    }
  ]
}
```

1) HYDRA and standard REST
Request flow:
```
GraphQL client ->
GraphQL server/middleware ->
multiple HYDRA server endpoints ->
Relational datastore?
```
From the GraphQL request, the middleware needs to know to first `GET /users/1`, resulting in this:

```json
{
  "@id": "http://example.org/users/1",
  "givenName": "Jane",
  "familyName": "Doe",
  "orders": "/orders?userId=1"
}
```
Then it needs to dereference the `orders` property.

Response flow:
```
Relational datastore? ->
multiple HYDRA server endpoint(s) ->
GraphQL server/middleware ->
GraphQL client
```
Middleware needs to frame responses in order to return just the requested data.

2) GraphQL (could alternatively use Falcor in a similar way)
Request flow:
```
GraphQL client ->
GraphQL server/middleware ->
Triplestore or Neo4J
```
Middleware converts GraphQL to SPARQL or [Cypher Query Language](http://neo4j.com/docs/stable/cypher-query-lang.html).

Response flow
```
Triplestore or Neo4J ->
GraphQL server/middleware ->
GraphQL client
```
Depending on the response from the triplestore, the middleware might need to do any of these: (convert to JSON? modify response to only include properties requested via GraphQL? modify shape of JSON to match nesting as requested via GraphQL?)

# ... missing content from gitter chat ...

@Mec-iS:
I don't have any C or C++ skill, sorry. But it's never late to learn.

In my opinion we should consider:
- anything that let us fast-prototyping. So I suggest to avoid to make a definitive choice, but just choose the stack that let us reach the minimum objective (the JSON-LD outcome you proposed). In this sense I would go with rdf-lib on appengine because there are no concerns about deployment and it can be used as a triples store. So I think for 1 is the most appropriate but no HUG support.
- once we have bigger needs we can switch to anything more defined (but probably more time-spending to maintain). I would like to use OrientDB, that is a good graphDB.

I have used many times openshift.com that is the Red Hat PaaS, it is free for the first app. You can install a lot of different webserver-database stack and it supports [Neo4J](https://github.com/hannelita/neo4j-openshift) and [OrientDB](https://github.com/jjfraz11/openshift-orientdb), and Python3+ servers. I finished my free quota there, but if you create an account and you have three cartridges for free (for each cartridge you can install a server or a db). We can run HUG there, with any supported DB or graphDB you want.

You should start a repository and dump this conversation in the wiki. I can help with the database, the Python server and the HYDRA JSON-LD endpoints/mapper.   

Yeah, I suggested to use Falcon server because it's specifically designed for serving APIs with less overhead.

The number 1 gives for sure more possibilities for horizontal integration with other technologies/standards, and gives also the possibility of serving a SPARQL endpoint beside the Hydra, to at least try some backward compatibility with other Linked Data.
Number 2 relegates the project to a JS only stack, that is not the best choice to be "cross-platform" among technologies/standards.

What characteristics the "multiple HYDRA endpoint server" should have? 
Beside parsing JSON, referencing, dereferencing, read/write the DB, etc?

> Do you think it's safe to limit our project to drawing from a single endpoint, at least for a start?

yeah, we can set a dedicated server or also an endpoint serving mock data, for the very beginning. So you can set up the middleware. Then we develop both sides in parallel. 
Another option could be to not integrate at the middleware level but at the Python server level (using the Python async library maybe), with the middleware dealing with only the endpoints and Python doing the needed integration in the back-end, as required by the middleware. This can be a design decision.

To be more specific, response flow:
```
1. database or triples store >
2. database HYDRA REST interface - mapping database 1-to-1 >
3. Python REST server >
4. graphQL middleware >
5. client
```
HYDRA is quite good at describing database resources. The middleware could use both the direct interface on the database(2) and/or the Python server(3), depending on what it needs.

https://github.com/Mec-iS/falcon-QL 

(see /things handler) I think it's a graphQL query.
I received a query from a graphQL client and parsed it, what is the next step in the stack?

A practical question:
I have two endpoints to fetch data from:
- a map of keywords and articles http://hypermedia.projectchronos.eu/visualize/articles/?api=true
- a list of keywords http://taxonomy.projectchronos.eu/concepts/c/ (see only the entry with "group": "keywords")

Suppose I want to establish a graphQL server to base a data-visualization front-end in BackBoneJS to visualize these endpoints. 
What are the advantages? The frontend would deal only with graphQL? graphQL can be an interface to multiple REST endpoints?