# [Prerequiste](#prerequisite)

In order to interact with Digicel's API, you need to retrieve the credentials for your business application.

To create and manage your credentials:

1) Go to the MonCash portal [test](https://sandbox.moncashbutton.digicelgroup.com/Moncash-business/)
   or [live](https://moncashbutton.digicelgroup.com/Moncash-business/)
2) Select your business or add a new one (Note the congratulation and return URL for `deep links` and web integration)
3) Retrieve the `clientID` and `clientSecret` to interact with the API
4) Retrieve the `BusinessKey`

You can use the **sandbox** to do tests.

Once completed testing contact the Digicel MonCash Business services team via email at `MFS_B.Services@digicelgroup.com`
in order to move to production/live and get the production credentials. 

⚠ These credentials will interact with the real-world wallets (yours and your client's).


💥 <small>IMPORTANT security note:</small>
<p><small>Save your business secret in a secure place. Do not share the file containing the secret. Change the secret from time to time.:  </small></p>
<ul>
<li><small>exclude <code>.env</code> from Git commits  </small></li>
<li><small>Use a third-party Secret manager/Vault to store the secret, for example, GCP Secret Manager</small></li>
<li>...</li>
</ul>


<table  width="100%">
<thead>
    <tr>
      <th width="800px" align="left"><kbd>Previous</kbd></th>
      <th width="800px" align="right"><kbd>Next</kbd></th>
    </tr>
  </thead>
<tbody   width="100%">
<tr>
<td align="left">
<a href="../wiki/EN🍉0-Introduction">◄ Introduction</a>
</td>
<td align="right">
<a href="../wiki/EN🍉2-Installation">Installation ►</a>
</td>
</tr>
<tbody>
</table>