Home page slider and custom field code
<?php
/**
 * Template Name: home
 *
 * @package WordPress
 * @subpackage Twenty_Fourteen
 * @since Twenty Fourteen 1.0
 */

get_header(); ?>

<div id="full_wrapper">
        <div id="home_slider_container">
            <ul class="home_slider cf">
                <?php   
                //get_field assign the one variable name ise $slider
                $sliders = get_field('home_slider');
                //use the foreach loop from the sliders as slider
                foreach ($sliders as $home_slider)
                   {
                    ?>
                <li title="<?php echo $home_slider['slider_title']; ?>">

                    <div class="slide_image">
                         <img src="<?php echo $home_slider['image']; ?>" alt="">
                     </div>
                     <div class="slider_text_content">
                        <div class="inner_text_content">   
                               <h2><?php echo $home_slider['slider_navigation_name']; ?></h2>
                               <p><?php echo $home_slider['summery']; ?><a href="<?php echo $home_slider['link']; ?>">VIEW KITCHENS</a></p>
                        </div>
                     </div>
                </li>
                <?php
                     //print_r($home_slider);
                     //exit;
                }  ?>
            </ul>
        </div>
        <div class="home_middle_container">
            <div class="wrapper cf">
                <div class="middle_left_content">
                    <h2><?php the_field("middle_conten_title"); ?></h2>
                    <h3><?php the_field("middle_content_tag"); ?></h3>
                    <p><?php the_field("middle_content_summery"); ?>
                    <a href="<?php the_field("why_choose_us_link"); ?>">Why Choose Us</a></p>
                </div>
                <div class="middle_right_img">
                    <img src="<?php the_field("middle_content_image"); ?>" alt="">
                    <div class="desc_img">
                        <?php the_field("image_description"); ?>
                    </div>
                </div>
                <div class="clear"><!-- --></div>
                <div class="testimonial_gold_box">
                    <div class="inner_block cf">
                        <h3><?php the_field("testimonial__thought"); ?></h3>
                        <?php the_field("testimonial_summery") ?>
                    </div>
                </div>
                
            </div>
        </div>
        <div class="clear"><!-- --></div>
        <div class="feature_remodel_container">
            <div class="wrapper cf">
                <div class="title">
                    <h4>Featured Remodel</h4>
                </div>
                <div class="left_feature_block">
                    <h3><?php the_field("feature_title"); ?></h3>
                    <p><?php the_field("feature_description"); ?><br><a href="<?php the_field("feature_link"); ?>">Berkheiser Bathroom > </a></p>
                </div>
                
                <div class="right_feature_block">
                    <div class="feature_img">
                        <img src="<?php the_field("feature_after_image"); ?>" alt="">
                        <span>Before</span>
                    </div>
                    <div class="feature_img m0">
                        <img src="<?php the_field("feature_before_image"); ?>" alt="">
                        <span>After</span>
                    </div>                    
                </div>
                <div class="clear mb80"><!-- --></div>
              </div>
        </div>
        <div class="push"><!-- --></div>
    </div>

<?php

get_footer();

----------------------------------------------------------Custom category code-----------------------------

<div id="inner_container" class="wrapper cf">
            <div class="inner_left_content cf">
                <h1>Articles</h1>
                
                <div id="article_listing">
                    <?php $loop = new WP_Query( array( 'post_type' => 'articles', 'posts_per_page' => -1 ) ); ?>
                    <?php while ( $loop->have_posts() ) : $loop->the_post(); //print_r($post); ?>
                    <div class="article_block">
                        <div class="art_img">
                            <?php echo get_the_post_thumbnail( $post->ID, 'image_large' );?>
                        </div>
                        <div class="art_content">
                          <a  href="<?php the_permalink(); ?>"><h3><?php echo get_the_title(); ?></h3></a>
                            <span class="art_date"><?php the_time('F j, Y'); ?></span>
                            <p><?php the_excerpt(); ?> </p>
                        </div>
                    </div>
                    <?php endwhile; wp_reset_query(); ?>
                   
                   <div class="page_nav mb80">
                        <ul>
                            <li class="first">Prev</li>
                            <li>1</li>
                            <li><a href="#">2</a></li>
                            <li><a href="#">3</a></li>
                            <li><a href="#">4</a></li>
                            <li><a href="#">Next</a></li>
                        </ul>
                    </div>
                </div>
            </div>
            <div class="inner_right_content">
                <div class="right_nav">
                    <div class="inner_nav_container">
                        <span class="title">Articles</span>
                        <ul>
                          <?php $loop = new WP_Query( array( 'post_type' => 'articles', 'posts_per_page' => -1 ) ); ?>
                          <?php while ( $loop->have_posts() ) : $loop->the_post(); ?>
                          <li><a href="<?php the_permalink(); ?>"><?php echo get_the_title(); ?></a></li>
                            <?php endwhile; wp_reset_query(); ?>
                            <li><a href="#">VIEW ALL</a></li>
                        </ul>
                    </div>
                </div>
                       <?php if ( is_active_sidebar( 'sidebar-2' ) ) : ?>
                        <div class="free_consult">
                            <?php dynamic_sidebar( 'sidebar-2' ); ?>
                        </div><!-- #primary-sidebar -->
                    <?php endif; ?>

                </div>
            </div>
        </div>
-------------------------Taxonomy data display code------------------
<div id="inner_container" class="wrapper">
            <h1>Explore Our Work</h1>
            <p>Incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. </p><br><br>
            <h2>Areas of Expertise</h2>
            <div class="our_work_container cf">
            <?php
                //list terms in a given taxonomy (useful as a widget for twentyten)
                
                //Taxonomy Slug = projects_cat
                $taxonomy = 'projects_cat';
                $tax_terms = get_terms($taxonomy,'orderby=count&hide_empty=0');
                //echo "<pre>";
                //print_r($tax_terms);
                $i = 1;
                foreach ($tax_terms as $myvalue) {
                    //print_r($myvalue);
                    if($i%3 == 0)
                    {
                        $myclass = "last";
                    }
                    else
                    {
                         $myclass = "";
                    }
                    ?>
                    <a href="<?php echo esc_attr(get_term_link($myvalue, $taxonomy)); ?>">
                    <div class="our_work_block <?php echo $myclass; ?>">
                    <img src="<?php echo esc_url( get_template_directory_uri() ); ?>/images/site/our_work_2.jpg" alt="">
                    <span></span>
                    <h3><?php echo $myvalue->name; ?></h3>
                    </div>
                    </a>
                    <?php
                    $i++;    
                    }
                ?>  
            </div>
        </div>
