Prefix: `$`

* `<>`: mandatory parameter
* `[]`: optional parameter

### General commands
| Commands | Aliases | Description |
|-|-|-|
| `ping` | up | Answers with a message (use to check if the bot is running) |
| `commands` | listcommands | Gives an URL to this page |

### Permissions commands
| Commands | Aliases | Description |
|-|-|-|
| `mods` | showmods, listmods | Lists all the mods for this current server |
| `allow <RoleID> [...RoleID]` | add, addmod | [Server owner only] Adds the role or the roles to the list of mods for this server |
| `revoke <RoleID> [...RoleID]` | removemod, rmmod | [Server owner only] Removes the role or the roles to the list of mods for this server |

### Blog commands
| Commands | Aliases | Description |
|-|-|-|
| `newpost` | new | [Mods only] Initializes a new empty post |
| `createcategory <CategoryName>` | newcategory, newcat, addcat, addcategory | [Mods only] Creates a new category |
| `listcategories` | listcat, lc, categories | [Mods only] |
| `removecategory <CategoryName>` | deletecategory, rmcat, yeetcat | [Mods only] |
| `settitle <Title>` | title | [Mods only] |
| `setcontent <MessageID> [...MessageIDs]` | content | [Mods only] Sets the content of the page currently being built |
| `preview` | sendpreview | [Mods only] Creates and sends the .md file that would be used to create the blog post |
| `publish` | finish, submit | [Mods only] Create the post page |
| `build` | rebuild | [Bot owner only] re-builds all the .md files for all servers |
