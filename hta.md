```html
<HEAD>
<HTA:APPLICATION innerborder="no" scroll="no" contextmenu="no" />
<TITLE>프로그램</TITLE>
<SCRIPT>
	CreateMNKPanel = function() {
		var panel = document.createElement("SPAN");
		panel.style.pixelWidth = 100;
		panel.style.pixelHeight = 100;
		panel.style.backgroundColor = "Red";
		panel.Cell = [];
		
		return panel;
	}

	window.onload = function() {
		GamePanel = CreateMNKPanel();
		document.body.appendChild(GamePanel);		
		//alert(GamePanel);
	}
</SCRIPT>
</HEAD>
<BODY style="margin:0 0 0 0;padding:0 0 0 0">
</BODY>
```