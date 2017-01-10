Welcome to the rd-ca-wrapper-template-2017 wiki!

# Registration
```
<div class="registration-page-container responsive">
```
```
https://secure2.convio.net/cfrca/site/TRR/
```

```javascript
<script>
if (window.location.href.indexOf("TRR") != -1) {
	jQuery('head').append('<link rel="stylesheet" href="assets/css/reg-style.css">');
	console.log('YOU\'RE ON THE REG FORM');
}
</script>
```

***TeamRaiser > Customize Pages***


## Step #1
### Participation Options

````
#participation_options_page
```
*Unique URL indicator:*  contains:`pg=ptype`
 
## Step #2
### Returning Participant Login

```
#user_type_page
```
*Unique URL indicator:*  contains:`pg=utype`

## Step #3
### Registration Information

```
#registration_options_page
```

URL contains: `pg=reg`
