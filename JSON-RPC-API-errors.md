<table>
<tr>
<td><strong>Code</strong></td>
<td><strong>Name</strong></td>
<td><strong>Description</strong></td>
</tr>
<tr class="err">
<td><code>-32600</code></td>
<td><code>RPC_INVALID_REQUEST</code></td>
<td>The JSON sent is not a valid JSON-RPC request object.</td>
</tr>
<tr class="err">
<td><code>-32601</code></td>
<td><code>RPC_METHOD_NOT_FOUND</code></td>
<td>The <code>method</code> specified in the JSON-RPC request is not available in MultiChain.</td>
</tr>
<tr class="err">
<td><code>-32602</code></td>
<td><code>RPC_INVALID_PARAMS</code></td>
<td>The parameters provided in the JSON-RPC request are not valid for the method that was called. In practice, this is not used &ndash; see instead <code> RPC_INVALID_PARAMETER</code> below.</td>
</tr>
<tr class="err">
<td><code>-32603</code></td>
<td><code>RPC_INTERNAL_ERROR</code></td>
<td>An internal error occurred while processing the JSON-RPC request (you should report this to us).</td>
</tr>
<tr class="err">
<td><code>-32700</code></td>
<td><code>RPC_PARSE_ERROR</code></td>
<td>The message sent cannot be parsed as a JSON-formatted string.</td>
</tr>
</table>
<h5>General application errors (from Bitcoin Core)</h5>
<table>
<tr class="err">
<td><code>-1</code></td>
<td><code>RPC_MISC_ERROR</code></td>
<td>A general language-level exception occurred (you should report this to us).</td>
</tr>
<tr class="err">
<td><code>-2</code></td>
<td><code>RPC_FORBIDDEN_BY_SAFE_MODE</code></td>
<td>MultiChain is in safe mode (not documented), and this command is not allowed in safe mode.</td>
</tr>
<tr class="err">
<td><code>-3</code></td>
<td><code>RPC_TYPE_ERROR</code></td>
<td>An unexpected type was passed as a parameter.</td>
</tr>
<tr class="err">
<td><code>-5</code></td>
<td><code>RPC_INVALID_ADDRESS_OR_KEY</code></td>
<td>An invalid address, public key or private key was passed as a parameter.</td>
</tr>
<tr class="err">
<td><code>-7</code></td>
<td><code>RPC_OUT_OF_MEMORY</code></td>
<td>MultiChain ran out of memory while performing the operation.</td>
</tr>
<tr class="err">
<td><code>-8</code></td>
<td><code>RPC_INVALID_PARAMETER</code></td>
<td>An invalid value was passed as a parameter.</td>
</tr>
<tr class="err">
<td><code>-20</code></td>
<td><code>RPC_DATABASE_ERROR</code></td>
<td>An error occurred in MultiChain&#8217;s internal database (you should report this to us).</td>
</tr>
<tr class="err">
<td><code>-22</code></td>
<td><code>RPC_DESERIALIZATION_ERROR</code></td>
<td>Error in parsing or validating a data structure that was provided in hexadecimal or base64 format.</td>
</tr>
<tr class="err">
<td><code>-25</code></td>
<td><code>RPC_TRANSACTION_ERROR</code></td>
<td>General error while verifying a submitted transaction or block (for now, if not signed properly).</td>
</tr>
<tr class="err">
<td><code>-26</code></td>
<td><code>RPC_TRANSACTION_REJECTED</code></td>
<td>Transaction or block was rejected by the blockchain network&#8217;s rules.</td>
</tr>
<tr class="err">
<td><code>-27</code></td>
<td><code>RPC_TRANSACTION_ALREADY_IN_CHAIN</code></td>
<td>Transaction rejected because it is already in the blockchain.</td>
</tr>
<tr class="err">
<td><code>-28</code></td>
<td><code>RPC_IN_WARMUP</code></td>
<td>MultiChain is still warming up and cannot yet response to this request.</td>
</tr>
</table>
<h5>General application errors (MultiChain specific)</h5>
<table>
<tr class="err">
<td><code>-701</code></td>
<td><code>RPC_NOT_ALLOWED</code></td>
<td>The requested action is not permitted for the entity or blockchain.</td>
</tr>
<tr class="err">
<td><code>-702</code></td>
<td><code>RPC_NOT_SUPPORTED</code></td>
<td>Action is not supported under these blockchain parameters or runtime parameters.</td>
</tr>
<tr class="err">
<td><code>-703</code></td>
<td><code>RPC_NOT_SUBSCRIBED</code></td>
<td>This node is not subscribed to the specified asset or stream.</td>
</tr>
<tr class="err">
<td><code>-704</code></td>
<td><code>RPC_INSUFFICIENT_PERMISSIONS</code></td>
<td>Address has insufficient permissions for the operation requested.</td>
</tr>
<tr class="err">
<td><code>-705</code></td>
<td><code>RPC_DUPLICATE_NAME</code></td>
<td>An entity with this name already exists on the blockchain.</td>
</tr>
<tr class="err">
<td><code>-706</code></td>
<td><code>RPC_UNCONFIRMED_ENTITY</code></td>
<td>The referred entity has not yet been confirmed (relevant for <a href="/developers/deprecated-protocols/">deprecated protocols</a>).</td>
</tr>
<tr class="err">
<td><code>-707</code></td>
<td><code>RPC_EXCHANGE_ERROR</code></td>
<td>An invalid exchange transaction was passed to one of the exchange APIs.</td>
</tr>
<tr class="err">
<td><code>-708</code></td>
<td><code>RPC_ENTITY_NOT_FOUND</code></td>
<td>The asset or stream reference in an API request or transaction was not found.</td>
</tr>
<tr class="err">
<td><code>-709</code></td>
<td><code>RPC_WALLET_ADDRESS_NOT_FOUND</code></td>
<td>The address provided was not found in the local node&#8217;s wallet.</td>
</tr>
<tr class="err">
<td><code>-710</code></td>
<td><code>RPC_TX_NOT_FOUND</code></td>
<td>The specified transaction (by txid) was not found.</td>
</tr>
<tr class="err">
<td><code>-711</code></td>
<td><code>RPC_BLOCK_NOT_FOUND</code></td>
<td>The specified block (by height or hash) was not found.</td>
</tr>
<tr class="err">
<td><code>-712</code></td>
<td><code>RPC_OUTPUT_NOT_FOUND</code></td>
<td>The specified (unspent) transaction output was not found.</td>
</tr>
<tr class="err">
<td><code>-713</code></td>
<td><code>RPC_OUTPUT_NOT_DATA</code></td>
<td>The specified transaction output does not contain any metadata to retrieve.</td>
</tr>
<tr class="err">
<td><code>-714</code></td>
<td><code>RPC_INPUTS_NOT_MINE</code></td>
<td>None of the inputs in this transaction (to be disabled) belong to this node&#8217;s wallet.</td>
</tr>
<tr class="err">
<td><code>-715</code></td>
<td><code>RPC_WALLET_OUTPUT_NOT_FOUND</code></td>
<td>The specified (unspent) transaction output was not found in this node&#8217;s wallet.</td>
</tr>
<tr class="err">
<td><code>-716</code></td>
<td><code>RPC_WALLET_NO_UNSPENT_OUTPUTS</code></td>
<td>This node&#8217;s wallet contains no unspent outputs for creating a new transaction.</td>
</tr>
<tr class="err">
<td><code>-717</code></td>
<td><code>RPC_GENERAL_FILE_ERROR</code></td>
<td>An error occurred when accessing the file path provided.</td>
</tr>
<tr class="err">
<td><code>-718</code></td>
<td><code>RPC_UPGRADE_REQUIRED</code></td>
<td>This blockchain has been upgraded and requires a more recent version of MultiChain.</td>
</tr>
</table>
<h5>Peer-to-peer client errors</h5>
<table>
<tr class="err">
<td><code>-9</code></td>
<td><code>RPC_CLIENT_NOT_CONNECTED</code></td>
<td>Operation not allowed because MultiChain is not connected to any other nodes.</td>
</tr>
<tr class="err">
<td><code>-10</code></td>
<td><code>RPC_CLIENT_IN_INITIAL_DOWNLOAD</code></td>
<td>Operation not allowed because MultiChain is still downloading the initial block chain.</td>
</tr>
<tr class="err">
<td><code>-23</code></td>
<td><code>RPC_CLIENT_NODE_ALREADY_ADDED</code></td>
<td>The node requested to be manually added has already been added before.</td>
</tr>
<tr class="err">
<td><code>-24</code></td>
<td><code>RPC_CLIENT_NODE_NOT_ADDED</code></td>
<td>This node was not manually added, so the requested information cannot be provided.</td>
</tr>
</table>
<h5>Wallet errors</h5>
<table>
<tr class="err">
<td><code>-4</code></td>
<td><code>RPC_WALLET_ERROR</code></td>
<td>A general error occurred with the node&#8217;s wallet (you should report this to us).</td>
</tr>
<tr class="err">
<td><code>-6</code></td>
<td><code>RPC_WALLET_INSUFFICIENT_FUNDS</code></td>
<td>The wallet or address has insufficient funds for this transaction.</td>
</tr>
<tr class="err">
<td><code>-11</code></td>
<td><code>RPC_WALLET_INVALID_ACCOUNT_NAME</code></td>
<td>An invalid account name was specified (note that accounts are deprecated).</td>
</tr>
<tr class="err">
<td><code>-12</code></td>
<td><code>RPC_WALLET_KEYPOOL_RAN_OUT</code></td>
<td>The wallet&#8217;s key pool ran out (please report this to us).</td>
</tr>
<tr class="err">
<td><code>-13</code></td>
<td><code>RPC_WALLET_UNLOCK_NEEDED</code></td>
<td>This operation requires the wallet to be unlocked using the <code>walletpassphrase</code> command.</td>
</tr>
<tr class="err">
<td><code>-14</code></td>
<td><code>RPC_WALLET_PASSPHRASE_INCORRECT</code></td>
<td>An incorrect wallet passphrase was provided.</td>
</tr>
<tr class="err">
<td><code>-15</code></td>
<td><code>RPC_WALLET_WRONG_ENC_STATE</code></td>
<td>A command was given in the wrong wallet encryption state.</td>
</tr>
<tr class="err">
<td><code>-16</code></td>
<td><code>RPC_WALLET_ENCRYPTION_FAILED</code></td>
<td>The wallet could not be encypted (you should report this to us).</td>
</tr>
</table>