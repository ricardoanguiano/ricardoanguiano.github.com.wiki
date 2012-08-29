# Transferring Domains Between Register.com and Network Solutions with simplified auth codes

August 29, 2012

When transferring domains from [Register.com](http://register.com/) to [Network Solutions](http://networksolutions.com/), it is best to **call** Register.com and request auth codes that are easily processed by Network Solutions and registrar-transfers.com, that do not contain any special characters except for the dollar sign.

* If your auth code looks like this, it won't work: `CVHqe+5)Dqh,c0p1`
* If your auth code looks like this, it will work: `c2$0000000268058556`

If you get the first type of auth code, the failure message from Network Solutions is: 

* `"The transfer request was unsuccessful because the Authorization Code submitted was invalid."`  

Using the register.com web site to generate auth codes will just generate more auth codes that don't result in a domain transfer.  You must call and ask for simplified auth codes.

The relevant twitter accounts are https://twitter.com/netsolcares and https://twitter.com/Register_com.  If you have an open issue with register.com and mention it to their twitter account the result is that you get an email from register.com support instructing you to call them.

How long did it take me to figure this out?  I started trying to transfer domains in November of 2011.  I didn't succeed in transferring all domains until August 2012.
