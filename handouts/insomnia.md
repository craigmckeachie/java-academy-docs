---
publish: true
title: Insomnia
section: Spring
order: 4
---

# Insomnia: Variables, Scripts and Everyday Tasks

How to do things in Insomnia, one task at a time. (Which verb, body and header does a request need? That's the [REST Cheat Sheet](/handouts/rest-cheat-sheet).)

| I want to... | Go to |
|---|---|
| stop typing `http://localhost:8080` in every request | [Variables](#variables) |
| know why a variable has the wrong value | [Which value wins?](#which-value-wins) |
| check the status code automatically | [Check a status code](#check-a-status-code) |
| stop copying the token by hand | [Save the token when you log in](#save-the-token-when-you-log-in) |
| check all my requests with one click | [Run a whole folder](#run-a-whole-folder) |
| organize, export or import my requests | [Everyday tasks](#everyday-tasks) |

## Variables

A **variable** is a name for a value you use in many requests, just like in Java. Insomnia keeps variables in an **environment**: a list of names and values.

| Without a variable | With one |
|---|---|
| `http://localhost:8080/api/actors` | <code v-pre>{{ baseUrl }}/api/actors</code> |

If the port changes, you change one value, not thirty requests.

### Make one for the whole collection

1. Open your collection. At the top right, click **Base Environment**, then the **pencil** next to **Collection Environment**. (Shortcut: **Cmd+E** on a Mac, **Ctrl+E** on Windows.)
2. In the empty row, type the name, `baseUrl`, and the value, `http://localhost:8080`. No slash at the end.
3. Click **Close**. It saves as you type.

![The Manage Environments window. Base Environment is selected, with three rows: baseUrl is http://localhost:8080, and userToken and adminToken each hold a long token.](/images/insomnia/collection-environment.png){.screenshot}

### Use it

Type <code v-pre>{{ baseUrl }}</code> where the value goes: two curly braces on each side. It turns into a colored **baseUrl** tag. It works in the URL, the body, the headers and the **Auth** tab.

**See the real value:** on the request's **Params** tab, **URL Preview** shows the finished URL. Or click the colored tag: **Live Preview** shows its value.

## Collection or folder?

Variables can live in two places, and this is the confusing part:

| | Collection environment | Folder environment |
|---|---|---|
| **Who can use it** | every request in the collection | only the requests in that folder |
| **How to open it** | **Base Environment** at the top right → the **pencil** | click the **folder's name** in the sidebar → the **Environment** tab |
| **Use it for** | almost everything: `baseUrl`, tokens | a value that's different for one folder |

![A folder named actors is selected in the sidebar, and its Environment tab is open, with one row: baseUrl is http://localhost:9090.](/images/insomnia/folder-environment.png){.screenshot}

The folder's tab may show `{}` instead of rows. Switch on **Table View** to get rows.

### Which value wins?

**The folder wins.** If both have a `baseUrl`, the requests in that folder use the folder's:

| | `baseUrl` | Requests that use it |
|---|---|---|
| Collection | `http://localhost:8080` | all the others |
| Folder **actors** | `http://localhost:9090` | the ones inside **actors** |

It's like Java: a local variable with the same name as a field hides the field. Insomnia looks in the closest place first, then further out.

> [!WARNING] "I changed it, and nothing happened"
> You changed the collection's value, but the folder has its own. Click the folder → **Environment**, and look for the same name. Delete that row (the trash can), and the collection's value is used again.
>
> Check this first in a collection **someone else made**: its folders often have their own values.

**Keep it simple:** put your variables in the collection, and leave the folders empty.

## Scripts

A **script** is a few lines of code that Insomnia runs for you. An **after-response** script runs when the answer comes back. Scripts are written in **JavaScript**, a different language from Java, but you only need to copy these and change the parts you need.

**Where it goes:** open the request → **Scripts** tab → **After-response** → paste → **Send**. Then look at the **Tests** tab on the right.

![A login request with its Scripts tab open on After-response, showing the two-part script from this page. On the right, the Tests tab says 1 / 1 and PASS, Status Code Is 200.](/images/insomnia/after-response-script.png){.screenshot}

### Check a status code

```js
insomnia.test("Status code is 200", function() {
    insomnia.expect(insomnia.response.code).to.equal(200);
});
```

| Part | Means |
|---|---|
| `"Status code is 200"` | the test's name. Write anything you like |
| `insomnia.response.code` | the status code that came back |
| `.to.equal(200)` | what you expect |

It's the same idea as `assertEquals(200, code)` in JUnit. Expecting something else? Change `200` in **both** places: 201 for a POST, 204 for a DELETE, 404 for an ID that doesn't exist.

When it fails, the **Tests** tab says why: `expected 404 to equal 200`.

### Check how many came back

```js
const body = insomnia.response.json();

insomnia.test("There are 77 products", function() {
    insomnia.expect(body.length).to.equal(77);
});
```

`insomnia.response.json()` is the JSON that came back. `const` makes a variable, like `final` in Java.

### Save the token when you log in

For a request that [logs in](/handouts/jwt). It checks the status code, then saves the token as a variable:

```js
insomnia.test("Status code is 200", function() {
    insomnia.expect(insomnia.response.code).to.equal(200);
});

const body = insomnia.response.json();
insomnia.environment.set("adminToken", body.token);
```

1. Paste it in **Log in as admin**. In **Log in as user**, use `"userToken"` instead.
2. Send both. Open the collection's environment: the two tokens are there. You don't have to make the variables first.
3. In a request that needs a token: **Auth** tab → **Bearer Token** → type <code v-pre>{{ adminToken }}</code> in **Token**.

From now on, when a token expires, send the login again. Every request gets the new token.

> [!NOTE] It saves to the collection
> `insomnia.environment.set` saves in the **collection's** environment. If a folder has its own `adminToken`, that old one still wins.

### Save the ID of what you just created

For a POST. Then your PUT and DELETE can use <code v-pre>{{ newActorId }}</code>:

```js
const body = insomnia.response.json();
insomnia.environment.set("newActorId", body.actorId);
```

`actorId` is the name in **your** JSON: for a product, it's `body.productId`. The DELETE's URL becomes <code v-pre>{{ baseUrl }}/api/actors/{{ newActorId }}</code>, so you always delete the one you just made.

## Run a whole folder

With a status check on each request, you can test your whole API at once:

1. Point at the folder, click its **⋯** menu, and scroll down to **Run Folder**.
2. Check the order: a login before the requests that need its token, a POST before its DELETE. Drag a request to move it.
3. Click **Run**. **Results** shows PASS or FAIL for each one.

It really sends them, so your POSTs and DELETEs really change the database. For the whole collection, use the collection's **⋯** menu → **Run API Collection**.

## Everyday tasks

| To... | Do this |
|---|---|
| make a folder | the collection's **⋯** menu → **New Folder** |
| make a request in a folder | the folder's **⋯** menu → **HTTP Request** |
| copy a request | its **⋯** menu → **Duplicate** |
| send JSON | **Body** tab → **JSON**. It adds the `Content-Type` header for you |
| send the request | **Cmd+Enter** (Mac) or **Ctrl+Enter** (Windows) |
| see an earlier response | click the time at the top right of the response ("Just Now") |
| save your collection in your project | [Export it](/handouts/northwind-api-part-2#save-your-insomnia-collection-in-the-project) |
| open a collection someone gave you | the collection's **⋯** menu → **From File** → choose the file → **Scan** → **Import**. In **Select API Collection**, pick **New API Collection** |

> [!WARNING] An export includes your variables
> Their values go into the file, and the file goes to GitHub. Practice tokens are fine, because they expire. Never put a real password or key in a variable you export.

## Stuck?

| What you see | Fix |
|---|---|
| **1 environment variable is missing** | Insomnia can't find that name. Check the spelling and the capitals in both places: `baseUrl`, not `baseURL`. Click **Cancel**, fix it, and send again. |
| The variable has an old or wrong value | The folder has its own: see [Which value wins?](#which-value-wins) |
| **Error: Couldn't connect to server** | Your app isn't running, or the port is wrong. Look at **URL Preview**. |
| **Tests** says **0 / 0** | The script is in another request, or under **Pre-request**. Move it to **After-response**, and send again. |
| **401**, and you use <code v-pre>{{ adminToken }}</code> | Send the login request again: the token expired or was never saved. |
| You imported a collection, and its variables are missing | You imported it into a collection you already had. Import it again as a **New API Collection**. |

## More information

- [Environments](https://developer.konghq.com/insomnia/environments/){target="_blank"} and [Scripts](https://developer.konghq.com/insomnia/scripts/){target="_blank"}, in Insomnia's documentation
