principles:	json-schema
		defined-type
			system-defined-type
			custom-defined-type:system-defined-type
		content
			content-item:system-defined-type
			content-item:file:system-defined-type
			content-item-list:content-item-rel (just a relation to a parent)

requires:
		taxonomy of defined-types (prototype inheritence)
		storage of defined-types (system,in-context)

		defined-type packaged with serialization/deserialization/?presentation-info

		ux-default data-driven list/item forms
			override list/item forms
			