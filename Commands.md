Default Prefix: `$`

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
| `createcategory <CategoryName>` | newcategory, newcat, addcat, addcategory | [Mods only] Creates a new category |
| `listcategories` | listcat, lc, categories | [Mods only] lists all the server's categories |
| `removecategory <CategoryName>` | deletecategory, rmcat, yeetcat | [Mods only] Removes the category |
| `newpost` | new | [Mods only] Initializes a new empty post |
| `settitle <Title>` | title | [Mods only] Sets the current post's title |
| `setcontent <MessageID> [...MessageIDs]` | content | [Mods only] Sets the content of the page currently being built |
| `preview <category>` | sendpreview | [Mods only] Creates and sends the .md file that would be used to create the blog post |
| `publish <category>` | finish, submit | [Mods only] Create the post page |
| `build` | rebuild | [Bot owner only] re-builds all the .md files for all servers |
