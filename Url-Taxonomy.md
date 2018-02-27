http://{tenant}.{root}.{tld}/{org-path}/{named-collection}/{collection}

named-collections
	members ::> content,lists,custom-collections
	custom-collections (user-content)
	events
	calendars
	todos
	content (loose-content)
	lists
	
content,lists,jschemas,members,todos

	scopes {public},{private},{org-path},{tenant}