```
<?php

// Create Admin Page
add_action( 'admin_menu', '_create_rbm_fh_options_page' );

// Output Admin Page
add_action( 'admin_init', '_register_rbm_fh_settings' );

// Add Fields to the Settings Page and its Sections, which function as Tabs here
add_filter( 'your_plugin_settings', '_add_settings_sections' );

function _create_rbm_fh_options_page() {
	
	add_options_page(
		__( 'Field Helpers Options Test', 'field-helpers-test' ), // Page Title
		__( 'Field Helpers Options Test', 'field-helpers-test' ), // Menu Title
		'manage_options', // Capability
		'field-helpers-test', // Slug
		'_rbm_fh_options_page'
	);
	
}

function _rbm_fh_options_page() {
	
	?>

	<div class="wrap">
		
		<?php
	
		$settings = apply_filters( 'your_plugin_settings', array() );
		
		$sections = $settings[ $_GET['page'] ];
	
		$active_section = false;
		if ( count( $sections ) > 1 && isset( $_GET['section'] ) ) {
			foreach ( $sections as $section_id => $section ) {
				if ( $section_id == $_GET['section'] ) {
					$active_section = $section;
					$active_section['id'] = $section_id;
					break;
				}
			}
		}
		else {
			$active_section = $sections[ key( $sections) ];
			$active_section['id'] = key( $sections );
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

		if ( count( $sections ) > 1 ) : $index = 0; ?>
			<ul class="subsubsub">
				<?php foreach ( $sections as $section_id => $section ) : ?>
					<li>
						<a href="<?php echo admin_url( "options-general.php?page={$_GET['page']}&section={$section_id}" ); ?>"
							<?php echo $section_id == $active_section['id'] ? 'class="current"' : ''; ?>>
							<?php echo isset( $section['tab_label'] ) ? $section['tab_label'] : $section['label']; ?>
						</a>

						<?php echo $index + 1 !== count( $sections ) ? ' | ' : ''; ?>
					</li>
				<?php 
	
					$index++;
	
				endforeach; ?>
			</ul>

			<div style="clear: both;"></div>

		<?php endif; ?>

		<h2><?php echo $active_section['label']; ?></h2>

		<form method="post" action="options.php">

			<?php settings_fields( $_GET['page'] . '_' . $active_section['id'] ); ?>

			<?php do_settings_sections( $_GET['page'] . '_' . $active_section['id'] ); ?>
			
			<?php if ( $active_section['args']['display_submit'] ) : ?>

				<?php submit_button(); ?>
			
			<?php endif; ?>

		</form>

	</div>

	<?php
	
}

function _register_rbm_fh_settings() {
	
	$settings = apply_filters( 'your_plugin_settings', array() );
	
	foreach ( $settings as $page => $page_sections ) {

		foreach ( $page_sections as $section_id => $section ) {
			
			add_settings_section(
				$section_id,
				null,
				null,
				$page . '_' . $section_id // Doing things this way allows the Settings Page to be re-usable
			);
			
			foreach ( $section['fields'] as $id => $setting ) {

				// Callback functions are defined elsewhere which are specific to this instance
				$callback = 'your_rbm_fh_prefix_do_field_' . $setting['type'];

				add_settings_field(
					$id,
					$setting['label'],
					( is_callable( $callback ) ) ? $callback : 'your_rbm_fh_prefix_missing_callback',
					$page . '_' . $section_id,
					$section_id,
					array_merge(
						array(
							'option_field' => true,
							'name'         => $id,
						),
						$setting['args']
					)
				);

				register_setting( $page . '_' . $section_id, 'rbm_fh_test_' . $id );
				
			}

		}

	}
	
}

function _add_settings_sections( $settings_sections = array() ) {
	
	$settings_sections = array(
		'field-helpers-test' => array(
			'main' => array(
				'tab_label' => __( 'General', 'field-helpers-test' ),
				'label' => __( 'General Settings', 'field-helpers-test' ),
				'fields' => array(
					'text_field' => array(
						'type' => 'text',
						'label' => __( 'Main Text Field', 'field-helpers-test' ),
						'args' => array(
						)
					),
				),
			),
			'not-main' => array(
				'tab_label' => __( 'Other', 'field-helpers-test' ),
				'label' => __( 'Other Settings', 'field-helpers-test' ),
				'fields' => array(
					'text_field_not_main' => array(
						'type' => 'text',
						'label' => __( 'Not Main Text Field', 'field-helpers-test' ),
						'args' => array(
						)
					),
				),
			),
		),
	);
	
	return $settings_sections;
	
}
```