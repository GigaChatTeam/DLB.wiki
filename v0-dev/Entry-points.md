# API

## Important notes
### Authorization in requests
Authorization (if necessary) is performed via `Authorization` HTTP header, in format `<user ID>-<user key>`
### SELF-methods
In this documentation, a method is marked "SELF-method" if it can use user ID from `Authorization` header. It may or may not use it depending on certain conditions being met.
### POST and Return format
As specified in `Content-Type` header.
### Argument types
`?` after type means "optional", `[]` means array. <br>
`TIMESTAMP` is [[TODO: add descripiton]] <br>
`SORTING` is [[TODO: add description]] <br>

# Account operations
<table>
    <tr>
        <td align="center" rowspan="2">Path</td>
        <td align="center" rowspan="2">HTTP method</td>
        <td align="center" rowspan="2">Self-method</td>
        <td align="center" rowspan="2">Access requirements</td>
        <td align="center" rowspan="2">Returns</td>
        <td align="center" colspan="2">HTTP parameters</td>
        <td align="center" rowspan="2">POST parameters</td>
    </tr> 
    <tr>
        <td align="center">Required</td>
        <td align="center">Optional</td>
    </tr>
    <tr>
        <td><code>accounts</code>/@<code>&lt;user&gt;</code></td>
        <td align="center">GET</td>
        <td align="center">Yes, if <code>user</code> is <code>"me"</code></td>
        <td align="center">None</td>
        <td>Information about an account (Note: "account" means things like banner, PFP, name E.T.C.)</td>
        <td>
            <ul>
                <li><code>user</code> - <code>INT64</code> | <code>"me"</code> - ID of requested user</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td align="center">-</td>
    </tr>
    <tr>
        <td><code>accounts</code>/@<code>&lt;user&gt;</code>/<code>profile</code></td>
        <td align="center">GET</td>
        <td align="center">Yes, if <code>user</code> is <code>"me"</code></td>
        <td align="center">A permission to view profile</td>
        <td>Profile of requested user (Note: "profile" means posts, comments and activity of the user)</td>
        <td>
            <ul>
                <li><code>user</code> - <code>INT64</code> | <code>"me"</code>: ID of requested user</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td align="center">-</td>
    </tr>
</table>

# Channel operations
<table>
    <tr>
        <td align="center" rowspan="2">Path</td>
        <td align="center" rowspan="2">HTTP method</td>
        <td align="center" rowspan="2">Is administrative</td>
        <td align="center" rowspan="2">Access requirements</td>
        <td align="center" rowspan="2">Returns>/td>
        <td align="center" colspan="2">HTTP parameters</td>
        <td align="center" rowspan="2">POST parameters</td>
    </tr>
    <tr>
        <td align="center">Required</td>
        <td align="center">Optional</td>
    </tr>
    <tr>
        <td rowspan="3"><code>channel</code>/<code>invitation</code></td>
        <td align="center">GET</td>
        <td align="center">False</td>
        <td align="center">None</td>
        <td>Information about the channel available with the invitation link</td>
        <td>
            <ul>
                <li><code>uri</code> - <code>STRING</code>: invitation link</li>
            </ul>
        </td>
        <td>
            <ul>
                <li><code>meta</code> - <code>BOOLEAN</code>: if false, request returns only channel ID</li>
            </ul>
        </td>
        <td align="center">-</td>
    </tr>
    <tr>
        <td align="center">POST</td>
        <td align="center">True</td>
        <td align="center">Permission</td>
        <td>Channel invitation link with some additional information</td>
        <td>
            <ul>
                <li><code>channel</code> - <code>INT64</code>: channel ID</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td>
            <ul>
                <li><code>expires</code> - <code>TIMESTAMP</code>: expiration timestamp</li>
                <li><code>max-uses</code> - <code>INT16</code>: maximum amount of usages</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td align="center">DELETE</td>
        <td align="center">True</td>
        <td align="center">Ownership | Permission</td>
        <td>Same as GET</td>
        <td>
            <ul>
                <li><code>uri</code> - <code>STRING</code>: invitation link</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td>
            <ul>
                <li><code>reason</code> - <code>STRING$?</code>: reason for deleting the link</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td><code>channel</code>/<code>&lt;channel&gt;</code></td>
        <td align="center">GET</td>
        <td align="center">False</td>
        <td align="center">Permission</td>
        <td>Information about the channel</td>
        <td align="center">-</td>
        <td align="center">-</td>
        <td align="center">-</td>
    </tr>
    <tr>
        <td rowspan="2"><code>channel</code>/<code>&lt;channel&gt;</code>/<code>message</code></td>
        <td align="center">GET</td>
        <td align="center">False</td>
        <td align="center">Permission</td>
        <td>Message data from requested channel with specified id</td>
        <td>
            <ul>
                <li><code>id</code> - <code>INT64</code>: ID of request message</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td align="center">-</td>
    </tr>
    <tr>
        <td align="center">POST</td>
        <td align="center">True</td>
        <td align="center">Permission</td>
        <td>Information about sent message</td>
        <td>
            <ul>
                <li><code>channel</code> - <code>INT64</code>: Channel ID (where to send new message)</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td>
            <ul>
                <li><code>type</code> - <code>STRING</code>: Message type</li>
                <li><code>data</code> - <code>STRING?</code>: Message text</li>
                <li><code>answer</code> - <code>INT64?</code>: Response ID</li>
                <li><code>files</code> - <code>INT64[]?</code>: Array of IDs of attached files</li>
                <li><code>media</code> - <code>INT64[][]?</code>: Media layout (See documentation: [[TODO: add link]])</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td rowspan="2"><code>channel</code>/<code>&lt;channel&gt;</code>/<code>messages</code></td>
        <td align="center">GET</td>
        <td align="center">False</td>
        <td align="center">Permission</td>
        <td>Information about messages</td>
        <td>
            <ul>
                <li><code>channel</code> - <code>INT64</code>: Channel ID</li>
            </ul>
        </td>
        <td>
            <ul>
                <li><code>start</code> - <code>TIMESTAMP</code>: oldest message</li>
                <li><code>end</code> - <code>TIMESTAMP</code>: latest message</li>
                <li><code>sort</code> - <code>SORT</code>: sorting key/type</li>
                <li><code>limit</code> - <code>INT64</code>: maximum amount of selected messages</li>
                <li><code>offset</code> - <code>INT64</code>: message selection offset from `start`</li>
            </ul>
        </td>
        <td align="center">-</td>
    </tr>
    <tr>
        <td align="center">DELETE</td>
        <td align="center">True</td>
        <td align="center">Authorization</td>
        <td>Information about deleted messages</td>
        <td>
            <ul>
                <li><code>channel</code> - <code>INT64</code>: Channel ID</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td>
            <ul>
                <li><code>start</code> - <code>TIMESTAMP</code>: oldest message </li>
                <li><code>end</code> - <code>TIMESTAMP</code>: latest message</li>
                <li><code>limit</code> - <code>INT64</code>: maximum messages to be deleted</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td><code>channel</code>/<code>&lt;channel&gt;</code>/<code>messages</code>/<code>edited</code></td>
        <td align="center">GET</td>
        <td align="center">True</td>
        <td align="center">Authorization</td>
        <td>Information about edited messages</td>
        <td>
            <ul>
                <li><code>channel</code> - <code>INT64</code>: Channel ID</li>
            </ul>
        </td>
        <td>
            <ul>
                <li><code>start</code> - <code>TIMESTAMP</code>: oldest message</li>
                <li><code>end</code> - <code>TIMESTAMP</code>: latest message</li>
                <li><code>sort</code> - <code>SORT</code>: sorting key/type</li>
                <li><code>limit</code> - <code>INT64</code>: maximum messages to be returned</li>
                <li><code>offset</code> - <code>INT64</code>: message selection offset, from `start`</li>
            </ul>
        </td>
        <td align="center">-</td>
    </tr>
    <tr>
        <td><code>channel</code>/<code>&lt;channel&gt;</code>/<code>messages</code>/<code>deleted</code></td>
        <td align="center">GET</td>
        <td align="center">True</td>
        <td align="center">Authorization</td>
        <td>Information about deleted messages</td>
        <td>
            <ul>
                <li><code>channel</code> - <code>INT64</code>: Channel ID</li>
            </ul>
        </td>
        <td>
            <ul>
                <li><code>start</code> - <code>TIMESTAMP</code>: oldest message </li>
                <li><code>end</code> - <code>TIMESTAMP</code>: latest message</li>
                <li><code>sort</code> - <code>SORT</code>: sorting key.type</li>
                <li><code>limit</code> - <code>INT64</code>: maximum returned messages</li>
                <li><code>offset</code> - <code>INT64</code>: message selection offset</li>
            </ul>
        </td>
        <td align="center">-</td>
    </tr>
</table>
