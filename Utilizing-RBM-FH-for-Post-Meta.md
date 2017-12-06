```
<?php

add_action( 'add_meta_boxes', '_rbm_fh_add_meta_boxes' );

function _rbm_fh_add_meta_boxes() {

        add_meta_box(
            'rbm-fh-test',
            __( 'Field Helpers Post Meta Test', <YOUR_TEXT_DOMAIN> ),
            '_rbm_fh_meta_box_content',
            'post',
            'normal',
            'default',
            array()
        );

}

function _rbm_fh_meta_box_content() {

        // Functions defined in "Helpful Functions" wiki Page
	your_rbm_fh_prefix_do_field_text( array(
		'name' => 'text_test',
		'group' => 'post-rbm-fh', // Used for auto-saving Post Meta
		'label' => __( 'Text Field', <YOUR_TEXT_DOMAIN> ),
		'input_class' => 'regular-text',
		'args' => array(
		)
	) );
	
        // This sets up all Fields in the 'post-rbm-fh' Group for Saving as Post Meta
	your_rbm_fh_prefix_fieldhelpers()->fields->save->initialize_fields( 'post-rbm-fh' );

}
```