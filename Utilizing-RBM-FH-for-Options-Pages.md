```
<?php

add_action( 'admin_menu', '_create_rbm_fh_options_page' );

add_action( 'admin_init', '_register_rbm_fh_settings' );

function _create_rbm_fh_options_page() {
	
	add_options_page(
		__( 'Field Helpers Options Test', <YOUR_TEXT_DOMAIN> ), // Page Title
		__( 'Field Helpers Options Test', <YOUR_TEXT_DOMAIN> ), // Menu Title
		'manage_options', // Capability
		'field-helpers-text', // Slug
		'_rbm_fh_options_page'
	);
	
}

function _rbm_fh_options_page() {
	
	?>

	<div class="wrap">
		
		<?php
	
                // This should likely be made into a Filter/Getter Method for any real-world application
		$sections = array(
			array(
				'id' => 'main',
				'settings_section' => 'field_helpers_test_main',
				'tab_label' => __( 'Main', <YOUR_TEXT_DOMAIN> ),
			),
			array(
				'id' => 'not_main',
				'settings_section' => 'field_helpers_test_not_main',
				'tab_label' => __( 'Not Main', <YOUR_TEXT_DOMAIN> ),
			),
		);
	
		$active_section = false;
		if ( count( $sections ) > 1 && isset( $_GET['section'] ) ) {
			foreach ( $sections as $section ) {
				if ( $section['id'] == $_GET['section'] ) {
					$active_section = $section;
					break;
				}
			}
		}
		else {
			$active_section = $sections[0];
		}
	
		if ( ! $active_section ) {
			return;
		}
	
		$active_section['args'] = wp_parse_args(
			isset( $active_section['args'] ) ? $active_section['args'] : array(),
			array(
				'display_submit' => true,
			)
		);

		if ( count( $sections ) > 1 ) : ?>
			<ul class="subsubsub">
				<?php foreach ( $sections as $i => $section ) : ?>
					<li>
						<a href="<?php echo admin_url( "options-general.php?page={$_GET['page']}&section={$section['id']}" ); ?>"
							<?php echo $section['id'] == $active_section['id'] ? 'class="current"' : ''; ?>>
							<?php echo isset( $section['tab_label'] ) ? $section['tab_label'] : $section['label']; ?>
						</a>

						<?php echo $i + 1 !== count( $sections) ? ' | ' : ''; ?>
					</li>
				<?php endforeach; ?>
			</ul>

			<div style="clear: both;"></div>

		<?php endif; ?>

		<h2><?php echo $active_section['label']; ?></h2>

		<form method="post" action="options.php">

			<?php settings_fields( $active_section['settings_section'] ); ?>

			<?php do_settings_sections( $active_section['settings_section'] ); ?>

			<?php submit_button(); ?>

		</form>

	</div>

	<?php
	
}

function _register_rbm_fh_settings() {
	
    // These should also likely be handled via a Filter and/or a Getter method
    $settings = array(
        'field_helpers_test_main' => array(
            'text_field' => array(
                'type' => 'text',
                'label' => __( 'Main Text Field', <YOUR_TEXT_DOMAIN> ),
                'section' => 'main',
                'args' => array(
                )
            ),
        ),
        'field_helpers_test_not_main' => array(
            'another_text_field' => array(
                'type' => 'text',
                'label' => __( 'Not Main Text Field', <YOUR_TEXT_DOMAIN> ),
                'section' => 'main',
                'args' => array(
                )
            ),
        )
    );
	
    foreach ( $settings as $page => $page_settings ) {
		
        // In this example, there's only one Tab for each Page.
        // A real-world situation should have a way to determine the Sections for each Page and loop through them
        // TODO: Improve this example to include this
        add_settings_section(
            'main',
            null,
            null,
            $page
        );
		
        foreach ( $page_settings as $id => $setting ) {
				
            // Callback functions are defined elsewhere which are specific to this instance
            $callback = 'your_rbm_fh_prefix_' . $setting['type'];
				
            add_settings_field(
                $id,
                $setting['label'],
                ( is_callable( $callback ) ) ? $callback : 'your_rbm_fh_prefix_ missing_callback',
                $page,
                $setting['section'],
                array_merge(
                    array(
                        'option_field' => true,
                        'name'         => $id,
                    ),
                    $setting['args']
                )
            );
				
            // This SHOULD match the ID used in the Field Helpers constructor
            register_setting( $page, <UNIQUE_ID> . $id );
				
        }
		
    }
	
}
```