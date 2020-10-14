This example was specifically written for the built-in `category` Taxonomy. Look at the following Actions to modify this for other Taxonomies:

- https://developer.wordpress.org/reference/hooks/taxonomy_edit_form_fields/
- https://developer.wordpress.org/reference/hooks/taxonomy_add_form_fields/
- https://developer.wordpress.org/reference/hooks/created_taxonomy/
- https://developer.wordpress.org/reference/hooks/edited_taxonomy/

```
<?php

/**
 * We're utilizing the Settings API normally restricted to Options Pages to output our Term Meta settings cleanly without having to write the DOM ourselves manually
 *
 * @since   {{VERSION}}
 * @return  void
 */
function rbm_fh_category_extra_meta_register() {

    add_settings_section(
        'main', // Settings Section
	__return_null(),
	__return_null(),
        'rbm-fh-category', // Page Slug.
    );

    $fields = rbm_fh_category_extra_meta_fields();

    foreach ( $fields as $field ) {
			
        $field = wp_parse_args( $field, array(
            'settings_label' => '',
            'description_tip' => false,
            'option_field' => true, // We're saving as Term Meta manually, but this will stop the Post Meta-related stuff from firing off
        ) );

        if ( isset( $field['label'] ) && $field['label'] ) {
            $field['settings_label'] = $field['label'];
            unset( $field['label'] );
        }
        
        $callback = ( is_callable( 'rbm_fh_do_field_' . $field['type'] ) ? 'rbm_fh_do_field_' . $field['type'] : ( ( is_callable( 'rbm_fh_missing_callback' ) ? 'rbm_fh_missing_callback' : '' ) ) );
        
        add_settings_field(
            $field['name'],
            $field['settings_label'],
            $callback,
            'rbm-fh-category',
            'main',
            $field
        );
        
    }

}

/**
 * Returns the Fields that will be used to generate the Term Meta settings
 *
 * @since   {{VERSION}}
 * @return  array  Array of Field Args
 */
function rbm_fh_category_extra_meta_fields() {

    $fields = array(
        array(
            'name' => 'color',
            'label' => __( 'Category Color', <YOUR_TEXT_DOMAIN> ),
            'type' => 'colorpicker',
        )
    );

    return apply_filters( 'rbm_fh_category_extra_meta_fields', $fields );

}

add_action( 'category_add_form_fields', 'rbm_fh_category_add_form_fields' );

/**
 * Outputs the generated Term Meta settings
 *
 * @since   {{VERSION}}
 * @return  void
 */
function rbm_fh_category_add_form_fields() {

    $fields = rbm_fh_category_extra_meta_fields();

    foreach ( $fields as $field ) {
			
        $field = wp_parse_args( $field, array(
            'description_tip' => false,
            'option_field' => true, // We're saving as Term Meta manually, but this will stop the Post Meta-related stuff from firing off
        ) );

        $callback = ( is_callable( 'rbm_fh_do_field_' . $field['type'] ) ? 'rbm_fh_do_field_' . $field['type'] : ( ( is_callable( 'rbm_fh_missing_callback' ) ? 'rbm_fh_missing_callback' : '' ) ) );

        echo '<div class="form-field">';
            $callback( $field );
        echo '</div>';

    }

    wp_nonce_field( 'rbm_fh_save_category_term_meta', 'rbm_fh_term_meta_nonce' );

}

add_action( 'category_edit_form_fields', 'rbm_fh_category_edit_form_fields', 10, 2 );

/**
 * Adds the Term Meta settings to the Edit Term form
 *
 * @param   WP_Term  $term      WP_Term Object
 * @param   string   $taxonomy  Taxonomy Slug
 *
 * @since   {{VERSION}}
 * @return  void                
 */
function rbm_fh_category_edit_form_fields( $term, $taxonomy ) {
    
    /**
     * Set the value for our field if Term Meta has been saved
     *
     * @param   array    $fields  Array of Field Args
     * @param   WP_Term  $term    WP_Term Object
     *
     * @since   {{VERSION}}
     * @return  array             Array of Field Args
     */
    add_filter( 'rbm_fh_category_extra_meta_fields', function( $fields ) use ( $term ) {

        $rbm_fh_prefix = rbm_fh()->instance['ID'];

        foreach ( $fields as &$field ) {

            if ( $term_meta = get_term_meta( $term->term_id, $rbm_fh_prefix . '_' . $field['name'], true ) ) {
                $field['value'] = $term_meta;
            }

        }

        return $fields;

    } );

    rbm_fh_category_extra_meta_register();

    do_settings_sections( 'rbm-fh-category' );

    wp_nonce_field( 'rbm_fh_save_category_term_meta', 'rbm_fh_term_meta_nonce' );

}

add_action( 'edited_category', 'rbm_fh_save_term_meta' );
add_action( 'create_category', 'rbm_fh_save_term_meta' );

/**
 * Saves our Term Meta
 *
 * @param   integer  $term_id  WP_Term ID
 *
 * @since   {{VERSION}}
 * @return  void
 */
function rbm_fh_save_term_meta( $term_id ) {

    if ( ! check_admin_referer( 'rbm_fh_save_category_term_meta', 'rbm_fh_term_meta_nonce' ) ) return;

    $rbm_fh_prefix = rbm_fh()->instance['ID'];
    $fields = rbm_fh_category_extra_meta_fields();

    foreach ( $fields as $field ) {

        if ( isset( $_POST[ $rbm_fh_prefix . '_' . $field['name'] ] ) ) {
            update_term_meta( $term_id, $rbm_fh_prefix . '_' . $field['name'], $_POST[ $rbm_fh_prefix . '_' . $field['name'] ] );
        }
        else {
            delete_term_meta( $term_id, $rbm_fh_prefix . '_' . $field['name'] );
        }

    }

}
```

---

To make the any Field Descriptions look more "native", you will want to add the following under `rbm-field-helpers/fields/views/field-description.php` as a template override in your Plugin/Theme:

```
<?php
/**
 * Field Description.
 *
 * @since 1.4.0
 * @updated 1.4.0
 *
 * @var string $type
 * @var array $args
 * @var string $name
 * @var mixed $value
 */

defined( 'ABSPATH' ) || die();
?>

<?php if ( $args['description'] ) : ?>

    <div class="fieldhelpers-field-description">
        <p class="description"><?php echo $args['description']; ?></p>
    </div>

<?php endif; ?>
```