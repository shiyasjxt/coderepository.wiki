@media print {
	body * {
		visibility: hidden;
	}
	
	.apply-now-link, .backtoresults{
		display: none;
	}
	
	#content,
	#content * {
		visibility: visible;
	}	
		
	#content {
		position: absolute;
		left: 0;
		top: 0;
	}
}