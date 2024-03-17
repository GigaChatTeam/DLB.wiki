# Important notes
## Authorization of requests
Authorization (if necessary) is performed via `Authorization` HTTP header, in the format `<user ID>-<user key>`
## SELF-Methods
Points are marked as SELF-Method if they can take the id from the authorization header for non-access operations

# Account operations
<table>
    <tr>
        <td align="center" rowspan="2">Path</td>
        <td align="center" rowspan="2">HTTP method</td>
        <td align="center" rowspan="2">Self-method</td>
        <td align="center" rowspan="2">Need authorization</td>
        <td align="center" rowspan="2">Returns on success</td>
        <td align="center" colspan="2">Parameters (GET or declaration on URL)</td>
        <td align="center" rowspan="2">POST form</td>
    </tr>
    <tr>
        <td align="center">Required</td>
        <td align="center">Optional</td>
    </tr>
    <tr>
        <td><code>accounts</code>/@<code>&lt;user&gt;</code></td>
        <td align="center">GET</td>
        <td align="center">On condition (<code>user</code> = <code>"me"</code>)</td>
        <td align="center">False</td>
        <td>Information about account of requested user</td>
        <td>
            <ul>
                <li><code>user</code> - <code>INT64</code>, <code>"me"</code>: ID of requested user</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td align="center">-</td>
    </tr>
    <tr>
        <td><code>accounts</code>/@<code>&lt;user&gt;</code>/<code>profile</code></td>
        <td align="center">GET</td>
        <td align="center">On condition (<code>user</code> = <code>"me"</code>)</td>
        <td align="center">Need permission</td>
        <td>Profile of requested user</td>
        <td>
            <ul>
                <li><code>user</code> - <code>INT64</code>, <code>"me"</code>: ID of requested user</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td align="center">-</td>
    </tr>
</table>

# Channels operations
<table>
    <tr>
        <td align="center" rowspan="2">Path</td>
        <td align="center" rowspan="2">HTTP method</td>
        <td align="center" rowspan="2">Is administration</td>
        <td align="center" rowspan="2">Need authorization</td>
        <td align="center" rowspan="2">Returns on success</td>
        <td align="center" colspan="2">Parameters (GET or declaration on URL)</td>
        <td align="center" rowspan="2">POST form</td>
    </tr>
    <tr>
        <td align="center">Required</td>
        <td align="center">Optional</td>
    </tr>
    <tr>
        <td rowspan="3"><code>channel</code>/<code>invitation</code></td>
        <td align="center">GET</td>
        <td align="center">False</td>
        <td align="center">False</td>
        <td>Meta information about the channel available via this invitation link</td>
        <td>
            <ul>
                <li><code>uri</code> - <code>STRING</code>: code of the invitation link</li>
            </ul>
        </td>
        <td>
            <ul>
                <li><code>meta</code> - <code>BOOLEAN</code>: if true, it returns only channel ID</li>
            </ul>
        </td>
        <td align="center">-</td>
    </tr>
    <tr>
        <td align="center">POST</td>
        <td align="center">Need permission</td>
        <td align="center">Need permission</td>
        <td>Link-invitation to the channel and information about it</td>
        <td>
            <ul>
                <li><code>channel</code> - <code>INT64</code>: channel ID to which you need to make an invitation link</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td>
            <ul>
                <li><code>expires</code> - <code>TIMESTAMP</code>: timestamp when the link expires</li>
                <li><code>max-uses</code> - <code>INT16</code>: maximum number of entries</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td align="center">DELETE</td>
        <td align="center">Owner<br>or need permission</td>
        <td align="center">True</td>
        <td>Meta information about the channel available via this invitation link</td>
        <td>
            <ul>
                <li><code>uri</code> - <code>STRING</code>: code of the invitation link</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td>
            <ul>
                <li><code>reason</code> - <code>STRING$?</code>: reason for deleting the invitation link</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td><code>channel</code>/<code>&lt;channel&gt;</code></td>
        <td align="center">GET</td>
        <td align="center">False</td>
        <td align="center">Need permission</td>
        <td>Meta information about the channel and information about the user's status in the channel</td>
        <td align="center">-</td>
        <td align="center">-</td>
        <td align="center">-</td>
    </tr>
    <tr>
        <td rowspan="2"><code>channel</code>/<code>&lt;channel&gt;</code>/<code>message</code></td>
        <td align="center">GET</td>
        <td align="center">False</td>
        <td align="center">Need permission</td>
        <td>Data of message from requested channel with specified id</td>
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
        <td align="center">Need permission</td>
        <td align="center">True</td>
        <td>Information about sent message</td>
        <td>
            <ul>
                <li><code>channel</code> - <code>INT64</code>: ID of channel to post new message</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td>
            <ul>
                <li><code>type</code> - <code>STRING</code>: type of new message</li>
                <li><code>data</code> - <code>STRING?</code>: text data of new message</li>
                <li><code>answer</code> - <code>INT64?</code>: ID of message that is being answered</li>
                <li><code>files</code> - <code>INT64[]?</code>: array of IDs attachments files</li>
                <li><code>media</code> - <code>INT64[][]?</code>: media group of message</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td rowspan="2"><code>channel</code>/<code>&lt;channel&gt;</code>/<code>messages</code></td>
        <td align="center">GET</td>
        <td align="center">False</td>
        <td align="center">Need permission</td>
        <td>Information about messages</td>
        <td>
            <ul>
                <li><code>channel</code> - <code>INT64</code>: ID of channel to load messages</li>
            </ul>
        </td>
        <td>
            <ul>
                <li><code>start</code> - <code>TIMESTAMP</code>: timestamp from which to start selection</li>
                <li><code>end</code> - <code>TIMESTAMP</code>: timestamp on which to end selection</li>
                <li><code>sort</code> - <code>SORT</code>: type of selection sorting</li>
                <li><code>limit</code> - <code>INT64</code>: limit of messages selection</li>
                <li><code>offset</code> - <code>INT64</code>: offset of messages selection</li>
            </ul>
        </td>
        <td align="center">-</td>
    </tr>
    <tr>
        <td align="center">DELETE</td>
        <td align="center">True</td>
        <td align="center">True</td>
        <td>Statistics of deleted messages</td>
        <td>
            <ul>
                <li><code>channel</code> - <code>INT64</code>: ID of channel to delete messages</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td>
            <ul>
                <li><code>start</code> - <code>TIMESTAMP</code>: timestamp from which to start deletion</li>
                <li><code>end</code> - <code>TIMESTAMP</code>: timestamp on which to end deletion</li>
                <li><code>sort</code> - <code>SORT</code>: type of deletion sorting</li>
                <li><code>limit</code> - <code>INT64</code>: limit of messages deletion</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td><code>channel</code>/<code>&lt;channel&gt;</code>/<code>messages</code>/<code>edited</code></td>
        <td align="center">GET</td>
        <td align="center">True</td>
        <td align="center">True</td>
        <td>Information about edited messages</td>
        <td>
            <ul>
                <li><code>channel</code> - <code>INT64</code>: ID of channel to load messages</li>
            </ul>
        </td>
        <td>
            <ul>
                <li><code>start</code> - <code>TIMESTAMP</code>: timestamp from which to start selection</li>
                <li><code>end</code> - <code>TIMESTAMP</code>: timestamp on which to end selection</li>
                <li><code>sort</code> - <code>SORT</code>: type of selection sorting</li>
                <li><code>limit</code> - <code>INT64</code>: limit of messages selection</li>
                <li><code>offset</code> - <code>INT64</code>: offset of messages selection</li>
            </ul>
        </td>
        <td align="center">-</td>
    </tr>
    <tr>
        <td><code>channel</code>/<code>&lt;channel&gt;</code>/<code>messages</code>/<code>deleted</code></td>
        <td align="center">GET</td>
        <td align="center">True</td>
        <td align="center">True</td>
        <td>Information about deleted messages</td>
        <td>
            <ul>
                <li><code>channel</code> - <code>INT64</code>: ID of channel to load messages</li>
            </ul>
        </td>
        <td>
            <ul>
                <li><code>start</code> - <code>TIMESTAMP</code>: timestamp from which to start selection</li>
                <li><code>end</code> - <code>TIMESTAMP</code>: timestamp on which to end selection</li>
                <li><code>sort</code> - <code>SORT</code>: type of selection sorting</li>
                <li><code>limit</code> - <code>INT64</code>: limit of messages selection</li>
                <li><code>offset</code> - <code>INT64</code>: offset of messages selection</li>
            </ul>
        </td>
        <td align="center">-</td>
    </tr>
</table>
