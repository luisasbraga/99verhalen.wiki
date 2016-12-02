//TUTORIAL BY ALESSIO ATZENI
// maakt form inloggen zichtbaar
$(document).ready(function () {
$('.active-links').click(function () {
        if ($('#signin-dropdown').is(":visible")) {
            $('#signin-dropdown').hide()
			$('#session').removeClass('active');
        } else {
            $('#signin-dropdown').show()
			$('#session').addClass('active');
        }
		return false;
    });
	$('#signin-dropdown').click(function(e) {
        e.stopPropagation();
    });
    $(document).click(function() {
        $('#signin-dropdown').hide();
		$('#session').removeClass('active');
    });
}); 

// maakt form wachtwoord vergeten zichtbaar
$(document).ready(function () {
$('.w_opvragen').click(function () {  //a href wachtwoord vergeten
        if ($('#ww_opvragen').is(":visible") ) {   // als section open is
            $('#ww_opvragen').hide()              // verberg section
			$('#session').removeClass('active'); // verwijder class active
        } else {                                // anders
            $('#ww_opvragen').show()           // laat section zien
			$('#session').addClass('active')  // voeg class "active" toe
            $('#signin-dropdown').hide();    // verberg inlog section
        }
		return false;
    });
    
  //back button: terug naar de inlogveld
  $('.back').click(function() {
        $('#ww_opvragen').hide();
		$('#session').removeClass('active');
        $('#signin-dropdown').show();
    });
    
  //als op icon gebruikt wordt gaat ww_opvragen dicht
  $('.active-links').click(function() {
      if ($('#ww_opvragen').is(":visible") ) {
        $('#ww_opvragen').hide();
		$('#session').removeClass('active');
        $('#signin-dropdown').hide();
      }
    });
    
    
	$('#ww_opvragen').click(function(e) {
        e.stopPropagation();
    });
    // door op de rest van de website te kikken verbergt de form
    $(document).click(function() {
        $('#ww_opvragen').hide();
		$('#session').removeClass('active');
    });
}); 
 
// maakt form registreren zichtbaar
$(document).ready(function () {
$('.registeer').click(function () {
        if ($('#registreren').is(":visible") ) {
            $('#registreren').hide()
			$('#session').removeClass('active');
        } else {
            $('#registreren').show()
			$('#session').addClass('active');
            $('#signin-dropdown').hide();
        }
		return false;
    });
    
    //back button: terug naar de inlogveld 
    $('.back').click(function() {
        $('#registreren').hide();
		$('#session').removeClass('active');
        $('#signin-dropdown').show();
    });
    
  //als op icon gebruikt wordt gaat registreren dicht
  $('.active-links').click(function() {
      if ($('#registreren').is(":visible") ) {
        $('#registreren').hide();
		$('#session').removeClass('active');
        $('#signin-dropdown').hide();
      }
    });
    
	$('#registreren').click(function(e) {
        e.stopPropagation();
    });
    // door op de rest van de website te kikken verbergt de form
    $(document).click(function() {
        $('#registreren').hide();
		$('#session').removeClass('active');
    });
});



// http://www.alessioatzeni.com/wp-content/tutorials/jquery/Signin-Dropdown-box-twitter-style/index.html#    https://codepen.io/THEORLAN2/pen/mPLPwj



// maakt filter zichtbaar voor scherm <775px
$(document).ready(function () {
$('.f_opvragen').click(function () {  //a href wachtwoord vergeten
        if ($('.filter').is(":visible") ) {   // als section open is
            $('.filter').hide()              // verberg section
			$('#f_kader').removeClass('active'); // verwijder class active
        } else {                                // anders
            $('.filter').show()           // laat section zien
			$('#f_kader').addClass('active')  // voeg class "active" toe
        }
		return false;
    });
    
  //back button: menu klapt in
  $('.back_f').click(function() {
        $('.filter').hide();
		$('#f_kader').removeClass('active');
    });
        
	$('.filter').click(function(e) {
        e.stopPropagation();
    });
}); 
 