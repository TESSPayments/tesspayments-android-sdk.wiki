<p>This page describes the TESS Payments Android SDK adapters.</p>
<h2><a id="user-content-adapters" class="anchor" aria-hidden="true" href="#adapters"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Adapters</h2>
<p>Adapter maps the raw Payment Platform API Action to the native Android SDK method.</p>
<p>All of the adapters listed in the AkuratecoSDK class as the inner object.</p>
<p>For example, to acquire the SALE adapter, call the following function:</p>
<div class="highlight highlight-source-kotlin notranslate position-relative overflow-auto"><pre><span class="pl-en">AkuratecoSDK</span>.<span class="pl-en">Adapter</span>.<span class="pl-en">SALE</span></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="AkuratecoSDK.Adapter.SALE" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path fill-rule="evenodd" d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 010 1.5h-1.5a.25.25 0 00-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 00.25-.25v-1.5a.75.75 0 011.5 0v1.5A1.75 1.75 0 019.25 16h-7.5A1.75 1.75 0 010 14.25v-7.5z"></path><path fill-rule="evenodd" d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0114.25 11h-7.5A1.75 1.75 0 015 9.25v-7.5zm1.75-.25a.25.25 0 00-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 00.25-.25v-7.5a.25.25 0 00-.25-.25h-7.5z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path fill-rule="evenodd" d="M13.78 4.22a.75.75 0 010 1.06l-7.25 7.25a.75.75 0 01-1.06 0L2.22 9.28a.75.75 0 011.06-1.06L6 10.94l6.72-6.72a.75.75 0 011.06 0z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<p>The acquiring of each Adapter will check the AkuratecoSDK initialization status.</p>
<p>The <code>AkuratecoSdkIsNotInitializedException</code> will be thrown in case of failed initialization.</p>
<p>This is the list of all possible TESS Payments Android SDK Adapters:</p>
<table role="table">
<thead>
<tr>
<th>Adapter</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://github.com/TESSPayments/tesspayments-android-sdk/wiki/SALE"><code>AkuratecoSDK.Adapter.SALE</code></a></td>
<td>Creates SALE or AUTH transaction</td>
</tr>
<tr>
<td><a href="https://github.com/TESSPayments/tesspayments-android-sdk/wiki/CAPTURE"><code>AkuratecoSDK.Adapter.CAPTURE</code></a></td>
<td>Creates CAPTURE transaction</td>
</tr>
<tr>
<td><a href="https://github.com/TESSPayments/tesspayments-android-sdk/wiki/CREDITVOID"><code>AkuratecoSDK.Adapter.CREDITVOID</code></a></td>
<td>Creates REVERSAL or REFUND transaction</td>
</tr>
<tr>
<td><a href="https://github.com/TESSPayments/tesspayments-android-sdk/wiki/GET_TRANS_STATUS"><code>AkuratecoSDK.Adapter.GET_TRANS_STATUS</code></a></td>
<td>Gets status of the transaction in Payment Platform</td>
</tr>
<tr>
<td><a href="https://github.com/TESSPayments/tesspayments-android-sdk/wiki/GET_TRANS_DETAILS"><code>AkuratecoSDK.Adapter.GET_TRANS_DETAILS</code></a></td>
<td>Gets details of the order from Payment platform</td>
</tr>
<tr>
<td><a href="https://github.com/TESSPayments/tesspayments-android-sdk/wiki/RECURRING_SALE"><code>AkuratecoSDK.Adapter.RECURRING_SALE</code></a></td>
<td>Creates SALE or AUTH transaction using previously used cardholder data</td>
</tr>
</tbody>
</table>
<h4><a id="user-content-go-to-models" class="anchor" aria-hidden="true" href="#go-to-models"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a><a href="https://github.com/TESSPayments/tesspayments-android-sdk/wiki/Models">Go to Models</a></h4>