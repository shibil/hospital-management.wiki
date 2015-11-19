Welcome to the hospital-management wiki!
This is the front end to capture user details

<?php  
/*********************************************************************************************
Date:   08-07-2015
Program Name  :form2.php
Purpose :should be able to enter patient details for patient assesment
Requirement ID: Not Available
Creation Date   :
Created By    : Shibil samad
Last Modified By    :Shibil samad
Modification Date :08-07-2015
Change Request/Bug Nos:B2HMS_M1_01
********************************************************************************************/
  	$id=$_GET['id'];
    $status=$_GET['status'];
	if(!$id){
		include('ss.php');
	}else{
		include('hmscon.php');
	}
?>
 <!DOCTYPE html>

<!--[if IEMobile 7]><html class='no-js iem7 oldie'><![endif]-->
<!--[if (IE 7)&!(IEMobile)]><html class='no-js ie7 oldie' lang='en'><![endif]-->
<!--[if (IE 8)&!(IEMobile)]><html class='no-js ie8 oldie' lang='en'><![endif]-->
<!--[if (IE 9)&!(IEMobile)]><html class='no-js ie9' lang='en'><![endif]-->
<!--[if (gt IE 9)|(gt IEMobile 7)]><!--><html class='no-js' lang='en'><!--<![endif]-->

	<head>
		<meta charset='utf-8'>
		<meta http-equiv='X-UA-Compatible' content='IE=edge,chrome=1'>

		<title>B2HMS</title>
		<meta name='description' content=''>
		<meta name='author' content=''>

		<!-- http://davidbcalhoun.com/2010/viewport-metatag -->
		<meta name='HandheldFriendly' content='True'>
		<meta name='MobileOptimized' content='320'>
		<meta name='viewport' content='width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no'>

		<!-- For all browsers -->
		<link rel='stylesheet' href='css/reset.css?v=1'>
		<link rel='stylesheet' href='css/style.css?v=1'>
		<link rel='stylesheet' href='css/colors.css?v=1'>
		<link rel='stylesheet' media='print' href='css/print.css?v=1'>
		<!-- For progressively larger displays -->
		<link rel='stylesheet' media='only all and (min-width: 480px)' href='css/480.css?v=1'>
		<link rel='stylesheet' media='only all and (min-width: 768px)' href='css/768.css?v=1'>
		<link rel='stylesheet' media='only all and (min-width: 992px)' href='css/992.css?v=1'>
		<link rel='stylesheet' media='only all and (min-width: 1200px)' href='css/1200.css?v=1'>
		<!-- For Retina displays -->
		<link rel='stylesheet' media='only all and (-webkit-min-device-pixel-ratio: 1.5), only screen and (-o-min-device-pixel-ratio: 3/2), only screen and (min-device-pixel-ratio: 1.5)' href='css/2x.css?v=1'>

		<!-- Webfonts -->
		<link href='http://fonts.googleapis.com/css?family=Open+Sans:300' rel='stylesheet' type='text/css'>

		<!-- Additional styles -->
		<link rel='stylesheet' href='css/styles/form.css?v=1'>
		<link rel='stylesheet' href='css/styles/switches.css?v=1'>

		<!-- glDatePicker -->
		<link rel='stylesheet' href='js/libs/glDatePicker/b2hms.css?v=1'>

		<!-- jQuery Form Validation -->
		<link rel='stylesheet' href='js/libs/formValidator/b2hms.validationEngine.css?v=1'>

		<!-- JavaScript at bottom except for Modernizr -->
		<script src='js/libs/modernizr.custom.js'></script>

		<!-- For Modern Browsers -->
		<link rel='shortcut icon' href='img/favicons/favicon.png'>
		<!-- For everything else -->
		<link rel='shortcut icon' href='img/favicons/favicon.ico'>
		<!-- For retina screens -->
		<link rel='apple-touch-icon-precomposed' sizes='114x114' href='img/favicons/apple-touch-icon-retina.png'>
		<!-- For iPad 1-->
		<link rel='apple-touch-icon-precomposed' sizes='72x72' href='img/favicons/apple-touch-icon-ipad.png'>
		<!-- For iPhone 3G, iPod Touch and Android -->
		<link rel='apple-touch-icon-precomposed' href='img/favicons/apple-touch-icon.png'>

		<!-- iOS web-app metas -->
		<meta name='apple-mobile-web-app-capable' content='yes'>
		<meta name='apple-mobile-web-app-status-bar-style' content='black'>

		<!-- Startup image for web apps -->
		<link rel='apple-touch-startup-image' href='img/splash/ipad-landscape.png' media='screen and (min-device-width: 481px) and (max-device-width: 1024px) and (orientation:landscape)'>
		<link rel='apple-touch-startup-image' href='img/splash/ipad-portrait.png' media='screen and (min-device-width: 481px) and (max-device-width: 1024px) and (orientation:portrait)'>
		<link rel='apple-touch-startup-image' href='img/splash/iphone.png' media='screen and (max-device-width: 320px)'>

		<!-- Microsoft clear type rendering -->
		<meta http-equiv='cleartype' content='on'>
	</head>

<body class='clearfix with-menu with-shortcuts'>

	<!-- Prompt IE 6 users to install Chrome Frame -->
	<!--[if lt IE 7]><p class='message red-gradient simpler'>Your browser is <em>ancient!</em> <a href='http://browsehappy.com/'>Upgrade to a different browser</a> or <a href='http://www.google.com/chromeframe/?redirect=true'>install Google Chrome Frame</a> to experience this site.</p><![endif]-->

	<!-- Title bar -->
	<header role='banner' id='title-bar'>
		<h2>B2HMS</h2>
	</header>

	<!-- Button to open/hide menu -->
	<a href='#' id='open-menu'><span>Menu</span></a>

	<!-- Button to open/hide shortcuts -->
	<a href='#' id='open-shortcuts'><span class='icon-thumbs'></span></a>

   <section role='main' id='main'>

		<noscript class='message black-gradient simpler'>Your browser does not support JavaScript! Some features won't work as expected...</noscript>

		<hgroup id='main-title' class='thin'>
			<h1>New Admission</h1>
		</hgroup>

 	<div class='with-padding'>
          <form action='webcam.php' method='post'>

			<div class='columns linen'>

              	<h3 class='thin underline'>&nbsp; &nbsp; Assesment</h3>
                 <div class='new-row nine-columns' >    </div>

                  <div class='three-columns' >
                     <?php
	                     //B2HMS_M1_02 incorporated $status variable to recieve the database operation from front end//
			             if(!$status){
				      		$query="SELECT * FROM tbl_enquiry where id='$id'";
				      		$action="insert";
			 	        }else{
			 	        	$query="SELECT * FROM assesment where id='$id'";
			 	        	$action="edit";
			 	        }

	 	         		 //B2HMS_M1_02 end
						$result=mysqli_query($dbcnx,$query) or die(mysql_error());
						$num=mysqli_num_rows($result) or die(mysql_error());
						$i=0;

						if ($i < $num)   {
						  $row = mysqli_fetch_array($result);
						  $f1=$row['patient_name'];
						  $f2=$row['town'];
						  $f3=$row['postal_code'];
						  $f4=$row['home'];
						  $f5=$row['telephone_no'];
						  $f6=$row['country'];
						  $f7=$row['contact_name'];
						  $f8=$row['sex'];

						}

				 	?>   
	</div>
 				<?php
					include ('mobile/Mobile_Detect.php');
					$detect = new Mobile_Detect();
					$mobile = "    <input type='file' name='myFile' id='myFile' class='input validate[required]' accept='image/*;capture=camera' /> ";
					$pc= "<input type='button' name='capture' value='upload image' onClick='showSlidingDiv()'/>"
       			 ?>
         	<div class="new-row three-columns" >
                <div class="block" id="slidingDiv">
			     	<script type="text/javascript" src="webcam1.js"></script>

					<!-- Configure a few settings -->
					<script language="JavaScript">
						webcam.set_api_url( 'webcam.php' );
						webcam.set_quality( 90 ); // JPEG quality (1 - 100)
						webcam.set_shutter_sound( true ); // play shutter click sound
					</script>

					<!-- Next, write the movie to the page at 320x240 -->

				    <script language="JavaScript">
						document.write( webcam.get_html(320, 240, 160, 120) );
					</script>


					<!-- Some buttons for controlling things -->
				    <form>
						<input type=button value="Configure..."  onClick="webcam.configure()">
						&nbsp;&nbsp;
						<input type=button value="Take Snapshot" onClick="take_snapshot()">
					</form>

					<!-- Code to handle the server response (see test.php) -->
					<script language="JavaScript">
						webcam.set_hook( 'onComplete', 'my_completion_handler' );

						function take_snapshot() {
							// take snapshot and upload to server
							document.getElementById('upload_results').innerHTML = '<h1></h1>';
							webcam.snap();
						}

						function my_completion_handler(msg) {
							// extract URL out of PHP output
							if (msg.match(/(http\:\/\/\S+)/)) {
								var image_url = RegExp.$1;
								// show JPEG image in page
								$('#upload_results').html('<img src="' + image_url + '">');
								
							$('#hidden1').val(image_url);
									
								// reset camera for another shot
								webcam.reset();
							}
							else alert("PHP Error: " + msg);
						}
					 </script>
   				</div>
   			 </div>
          	<div class="seven-columns">
   			</div>

     	 <div class="four-columns" >
      		<input type="hidden" name="hidden1" id="hidden1" />
   		 </div>
		<div class="new-row nine-columns" >

   		 </div>
     	 <div class="three-columns"   id="upload_results" >
		    <?php
		        if ($detect->isMobile() ){
		    		echo $mobile;
		   		}else if ($detect->isTablet() ){
		    		echo $mobile;
		   		}else{
					echo $pc;
				}
       		?>
      </div>

         <div class="six-columns twelve-columns-tablet">
                    <p class="button-height inline-label">
                    		<label for="pname" class="label2">Name of Patient</label>
							<input type="text" name="name" id="name" class="input validate[required]" value="<?php echo $f1;?>">
						</p>

                       <input type="hidden"value="<?php echo $id;?>" name="hidden"/>
                    <p class="button-height inline-label">
                         	<label for="dob" class="label2">DOB</label>
                                   <span class="input">
                                    	<span class="icon-calendar"></span>
                                          	<input type="text" class="input-unstyled datepicker" name="dob" id="dob" value="">
                                    </span>
                         </p>
                           <p class="button-height inline-label">
						    	<label for="sex" class="label2">sex</label>
						    	<input type="text" name="sex" id="sex" class="input validate[required]" value="<?php echo $f8;?>" data-tooltip-options='{"position":"right"}'>
						</p>
                        <p class="button-height inline-label">
						        	<label for="town" class="label2">Town</label>

							        <input type="text" name="town" id="validation-4" class="input validate[required]" value="<?php echo $f2;?>">
						</p>
                       <p class="button-height inline-label">
						    	<label for="post" class="label2">Post Code</label>
			                	<input type="text" name="post" id="post" class="input validate[required,minSize[6]]" value="<?php echo $f3;?>">
						</p>
                      	<p class="button-height inline-label">
						        	<label for="visit" class="label2">Visited At</label>
						    	<input type="text" name="visit" id="visit" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>

                       <p class="button-height inline-label">
						    	<label for="nhs" class="label2">NHS Number</label>
						    	<input type="text" name="nhs" id="nhs" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>

                    <h4>Next of kin</h4>
   <input type="hidden" name="action" value="<?php echo $action;?>" />
     <input type="hidden" name="id" value="<?php echo $id;?>" />
                         <p class="left-column inline-label">
                        	<label for="kin_name" class="label2">Name</label>
							<input type="text" name="kin_name"  id="kin_name"  class="input validate[required]" value="<?php echo $f7;?>" data-tooltip-options='{"position":"right"}'>
						</p>
                        <p class="left-column inline-label">
							<label for="kin_address" class="label2">Address</label>
							<input type="text" name="kin_address" id="kin_address" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>
                        <h4>GP</h4>
                        <p class="left-column inline-label">
							<label for="gp" class="label2">GP</label>
							<input type="text" name="gp" id="gp" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>
                          <p class="left-column inline-label">
							<label for="gp_telephone" class="label2">GP Telphone Number</label>
							<input type="text" name="gp_telephone" id="gp_telephone" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>

  </div>

				<div class="six-columns twelve-columns-tablet">
                           <p class="button-height inline-label">
							<label for="Preferred_name" class="label2">Preferred Name</label>
							<input type="text" name="Preferred_name" id="Preferred_name" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>
                            <p class="button-height inline-label">
							<label for="home" class="label2">Home Address</label>
							<input type="text" name="home" id="home" class="input validate[required]" value="<?php echo $f4;?>" data-tooltip-options='{"position":"right"}'>
						</p>
            <p class="button-height inline-label">
							<label for="country" class="label2">County</label>
							<input type="text" name="country" id="country" class="input validate[required]" value="<?php echo $f6;?>" data-tooltip-options='{"position":"right"}'>
						</p>
                 <p class="right-column inline-label">
							<label for="telephone" class="label2">Telephone Number</label>
							<input type="text" name="telephone" id="telephone" class="input validate[required]" value="<?php echo $f5;?>" data-tooltip-options='{"position":"right"}'>
						</p>
                   <p class="button-height inline-label">
							<label for="funder" class="label2">Funded By</label>
							<input type="text" name="funder" id="funder" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>
                        <p class="button-height inline-label">
							<label for="ni_no" class="label2">NI Number</label>
							<input type="text" name="ni_no" id="ni_no" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>

							<p class="right-column inline-label">
                        	<label for="kin_relation" class="label2">&nbsp;&nbsp;</label>
						</p>
                        	<p class="right-column inline-label">
                        	<label for="kin_relation" class="label2">&nbsp;&nbsp;</label>
						</p>

                           	<p class="right-column inline-label">
                        	<label for="kin_relation" class="label2">Relationship to Patient</label>
							<input type="text" name="kin_relation" id="kin_relation" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>
                         <p class="right-column inline-label">
							<label for="contact_no" class="label2">Contact Number</label>
							<input type="text" name="contact_no" id="contact_no" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>
						<p class="right-column inline-label">
                        	<label for="kin_relation" class="label2">&nbsp;&nbsp;</label>
						</p>
                           <p class="right-column inline-label">
							<label for="practice" class="label2">Practice</label>
							<input type="text" name="practice" id="practice"  class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>
                          <p class="right-column inline-label">
							<label for="gp_fax" class="label2">GP Fax</label>
							<input type="text" name="gp_fax" id="gp_fax" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>
				</div>


            <div class="ten-columns twelve-columns-tablet">
              <p class="button-height inline-label">
                       	<label for="autoexpanding" class="label2">Medical History</label>
                        <textarea name="autoexpanding1" id="autoexpanding1" class="input full-width autoexpanding"></textarea>
                      </p>
                  <p class="right-column inline-label">
                       	<label for="autoexpanding2" class="label2">Mental Health History</label>
                        <textarea name="autoexpanding2" id="autoexpanding2" class="input full-width autoexpanding"></textarea>
                      </p>
                      <p class="right-column inline-label">
                       	<label for="autoexpanding3" class="label2">Behaviour History</label>
                        <textarea name="autoexpanding3" id="autoexpanding3" class="input full-width autoexpanding"></textarea>
                      </p>
                      </div>
               <div class="six-columns twelve-columns-tablet">

                   <h4>Medication</h4>

            <p class="button-height inline-label">
							<label for="med_name" class="label2">Name</label>
							<input type="text" name="med_name" id="med_name" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>
                      <p class="button-height inline-label">
							<label for="route" class="label2">Route</label>
							<input type="text" name="route" id="route" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>

  </div>

    <div class="six-columns twelve-columns-tablet">
   <p class="button-height inline-label">
							<label for="frequency" class="label2">Time Frequency</label>
							<input type="text" name="frequency" id="frequency" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>
                               <p class="right-column inline-label">
							<label for="dose" class="label2">Dose</label>
							<input type="text" name="dose" id="dose" class="input validate[required]" value="" data-tooltip-options='{"position":"right"}'>
						</p>
                          <p class="button-height inline-label">
                         <label for="medicating" class="label2">Self Medicating</label>
							<select id="medicating" name="medicating" >
								<option value="">Please select</option>
								<option value="1">Yes</option>
								<option value="2">No</option>
								</select>
						</p>
                        </div>
                             <div class="ten-columns twelve-columns-tablet">
                              <p class="button-height inline-label">
                       	<label for="notes" class="label2">Notes</label>
                        <textarea name="notes" id="notes" class="input full-width autoexpanding"></textarea>
                      </p>

                      <p>
                      <input type="submit" name="approve" class="button blue-gradient" value="Approve" />
                        <input type="submit" name="disapprove" class="button blue-gradient" value="Disapprove" />

                      </p>
                         </div>

 </div>





       </form>

        </div>


	</section>
	<!-- End main content -->
<!-- Side tabs shortcuts -->
   <ul id="shortcuts" role="complementary" class="children-tooltip tooltip">

		<li><a href="form1.php" class="shortcut-newadmission" title="New Admission">New Admission</a></li>
		<li  class="current"><a href="nursing.php" class="shortcut-nursing" title="Nurses">nursing</a></li>
		<li><a href="administration.php" class="shortcut-administration" title="Administration">administration</a></li>
		<li><a href="504.html" class="shortcut-HR" title="HR">HR</a></li>
        <li><a href="504.html" class="shortcut-staff" title="Staffs">staff</a></li>
        <li><a href="gp&pharmacy.php" class="shortcut-doctor" title="Doctor">doctor</a></li>
           <li id="alerts" ><a href="alerts.php"  id="alert"class="shortcut-alerts" title="Alerts">alerts</a></li>
        <li><a href="504.html" class="shortcut-reports" title="Report">reports</a></li>
        <li><a href="504.html" class="shortcut-security" title="Security">security</a></li>
        <li><a href="504.html" class="shortcut-kitchen" title="Kitchen">kitchen</a></li>
        <li><a href="504.html" class="shortcut-laundry" title="Laundry">laundry</a></li>
        <li><a href="504.html"class="shortcut-maintenance" title="Maintenance">maintenance</a></li>

	</ul>
		<script>

function changeClass(){
document.getElementById("alerts").setAttribute("class", "current");
document.getElementById("alert").setAttribute("href", "dpalrt.php");
}
var pid="<?php echo $pid?>";//<?php echo $id;?>;
//var pd='<?php echo $f1;?>';
window.setInterval(function(){
        $.ajax({
        		'type': "POST",
                'url' : 'iftst3.php',
                'data' : "pid=" + pid,
                'success' : function(msg){
                  if(msg == "0"){
                   // alert('You havent given the Medicine to ' + pd +'.');
                   changeClass();
                      }
                //alert(msg);
                }
        });
}, 5000);
//THis thing occurs every 5 seconds

 
</script>
  <!-- Sidebar/drop-down menu -->
  <section id="menu" role="complementary">

    <!-- This wrapper is used by several responsive layouts -->
    <div id="menu-content">

      <header>
        Administrator
      </header>

      <div id="profile">
        <img src="img/user.png" width="64" height="64" alt="User name" class="user-icon">
        Hello
        <span class="name">John <b>Doe</b></span>
      </div>

      <!-- By default, this section is made for 4 icons, see the doc to learn how to change this, in "basic markup explained" -->
      <ul id="access" class="children-tooltip">
        <li><a href="inbox.html" title="Messages"><span class="icon-inbox"></span><span class="count">2</span></a></li>
        <li><a href="calendars.html" title="Calendar"><span class="icon-calendar"></span></a></li>
        <li><a href="login.html" title="Profile"><span class="icon-user"></span></a></li>
        <li class="disabled"><span class="icon-gear"></span></li>
      </ul>
           
			<section class="navigable">
			    <ul class="big-menu">


							<li><a href="form1.php">Enquiry</a></li>
							<li><a href="patient_assesment.php" class="current navigable-current">Patient assesment</a></li>



														<li class="with-right-arrow">
                            	<span><span class="list-count">4</span>Patient Arrival</span>
								<ul class="big-menu">
                                    <li><a href="personalInfo.php">Personal Information</a></li>
                                    <li><a href="imagemap2.php">Body map</a></li>
                                    <li><a href="belongings.php">Personal Belongings</a></li>

                                    						<li class="with-right-arrow">
                            	<span><span class="list-count">9</span>Assesment</span>
							                 	<ul class="big-menu">
                                    <li><a href="frase.php" >FRASE risk assesment</a></li>
									                  <li><a href="barthel.php">Barthel Dependency Assesment</a></li>
									                  <li><a href="cape.php">CAPE Dependency Assesment</a></li>
                                    <li><a href="continence.php">Continence Assesment</a></li>
								                  	<li><a href="manual_handling.php">Manual Handling</a></li>
                                <!---    <li><a href="movingHandling.php">Moving and Handling</a></li> -->
                                    <li><a href="must.php">Must Assesment</a></li>
									                  <li><a href="nightcare.php">Night Care Assesment</a></li>
								                  		
								    <li><a href="waterflow.php" >Water flow Risk Assesment</a></li>
								     <li><a href="assesment_history.php">Assessment History</a></li>
								  
								                </ul>
							</li>
                            <li><a href="med_management.php">Medication Management</a></li>
                            <li><a href="careplan.php">Care plan</a></li>
									<li><a href="lifestory.php">Life story</a></li>
       
								</ul>
							</li>

						</ul>


			</section>



		</div>
		<!-- End content wrapper -->

		<!-- This is optional -->


	</section>
	<!-- End sidebar/drop-down menu -->

	<!-- JavaScript at the bottom for fast page loading -->

	<!-- Scripts -->
 	<script src="js/libs/jquery-1.8.2.min.js"></script>
	<script src="js/setup.js"></script>

	<!-- Template functions -->
	<script src="js/b2hms.input.js"></script>
	<script src="js/b2hms.navigable.js"></script>
	<script src="js/b2hms.notify.js"></script>
	<script src="js/b2hms.scroll.js"></script>
	<script src="js/b2hms.tooltip.js"></script>

	<!-- glDatePicker -->
	<script src="js/libs/glDatePicker/glDatePicker.min.js?v=1"></script>

	<!-- jQuery Form Validation -->
	<script src="js/libs/formValidator/jquery.validationEngine.js?v=1"></script>
	<script src="js/libs/formValidator/languages/jquery.validationEngine-en.js?v=1"></script>

	<script>

		// Call template init (optional, but faster if called manually)
		$.template.init();

		// Color
		$('#anthracite-inputs').change(function()
		{
			$('#main')[this.checked ? 'addClass' : 'removeClass']('black-inputs');
		});

		// Switches mode
		$('#switch-mode').change(function()
		{
			$('#switch-wrapper')[this.checked ? 'addClass' : 'removeClass']('reversed-switches');
		});

		// Disabled switches
		$('#switch-enable').change(function()
		{
			$('#disabled-switches').children()[this.checked ? 'enableInput' : 'disableInput']();
		});

		// Tooltip menu
		$('#select-tooltip').menuTooltip($('#select-context').hide(), {
			classes: ['no-padding']
		});

		// Date picker
		$('.datepicker').glDatePicker({ zIndex: 100 });

		// Form validation
		$('form').validationEngine();

	</script>
  	<script>
     //hidden division

        jQuery(document).ready(function abc($) {
    				 $("#slidingDiv").hide();
   		});
		function showSlidingDiv(){
		$("#slidingDiv").animate({"height": "toggle"}, { duration: 500 });
		}        //
		//area in text box
		function bodyPart(name){
		  document.myform.fname.value = name
		}
    </script>

</body>
</html>