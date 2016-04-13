` fetch(`/doLogin?name=${username}&password=${password}`)`  
		`.then(response => response.json())`  
		`.then(json => {`
			`if(json.status==='OK'){`
				`dispatch(login(username));`  
				`window.location='/main';`  
			`}else{`    
				`alert(json.des);`  
				`window.location='/';`  
			`}`  
		`});`  
_在doLogin接口中用session存储username，再次请求接口时无法获取session（使用ajax则可以）_

**这是由于fetch与ajax的差异造成，默认情况下fetch并不会发送任何cookies到服务端，所以导致request不带session**

解决方案：
` fetch(`/doLogin?name=${username}&password=${password}`,{credentials: 'same-origin'})`
		`.then(response => response.json())`
		`.then(json => {`
			`if(json.status==='OK'){`
				`dispatch(login(username));`
				`window.location='/main';`
			`}else{`
				`alert(json.des);`
				`window.location='/';`
			`}`
		`});`

添加{credentials:'same-origin'}同一个域
{credentials:'include'}跨域

_By default, fetch won't send any cookies to the server, resulting in unauthenticated requests if the site relies on maintaining a user session._
https://github.com/github/fetch/blob/c23c3f9b3aa3e2bcc8853cc0b1b08830068e6163/README.md#sending-cookies