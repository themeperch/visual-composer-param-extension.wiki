**Image upload**
`array(
	                'type' => 'pvct_image_upload',
	                'value' => '',
	                'heading' => 'Image upload',
	                'param_name' => 'image',
	                'admin_label' => true
	            )`
**Number**
`array(
					'type' => 'pvct_number',
					'heading' => __('Number', 'pvct'),
					'param_name' => 'number',
					'value' => 0,
					'min' => -1,
					'max' => '100',
					'step' => '1',
					'description' => '',
					'admin_label' => true
				)`
**Select**
`array(`
					`'type' => 'pvct_select',`
					`'heading' => __('Perch select', 'pvct'),`
					`'param_name' => 'pvct_select',`
					`'value' =>  array(`
								`'h1' => __( 'H1', 'pvct' ),`
								`'h2' => __( 'H2', 'pvct' ),`
								`'h3' => __( 'H3', 'pvct' ),`
								`'h4' => __( 'H4', 'pvct' ),`
								`'h5' => __( 'H5', 'pvct' ),`
								`'h6' => __( 'H6', 'pvct' ),`
							`),`
					`'admin_label' => true`
				`)`
**Multiple select**
`array(`
					`'type' => 'pvct_select',`
`'multiple' => 'multiple',`
					`'heading' => __('Perch select', 'pvct'),`
					`'param_name' => 'select',`
					`'value' =>  array(`
								`'h1' => __( 'H1', 'pvct' ),`
								`'h2' => __( 'H2', 'pvct' ),`
								`'h3' => __( 'H3', 'pvct' ),`
								`'h4' => __( 'H4', 'pvct' ),`
								`'h5' => __( 'H5', 'pvct' ),`
								`'h6' => __( 'H6', 'pvct' ),`
							`),`
					`'admin_label' => true`
				`)`