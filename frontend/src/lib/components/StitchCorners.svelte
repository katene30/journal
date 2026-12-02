<!--
	Decorative stitched corners behind a page.
	entry: upper-left-stitch.svg and lower-right-stitch.svg (New Entry)
	home:  home-top-left.svg and home-btm-right.svg (Home)
	Inlined so the stroke colour comes from CSS (currentColor).
-->
<script lang="ts">
	interface Props {
		variant?: 'entry' | 'home';
	}

	let { variant = 'entry' }: Props = $props();
</script>

<div class="stitches stitches--{variant}" aria-hidden="true">
	{#if variant === 'home'}
		<svg class="stitches__tl" viewBox="0 0 799 1028" fill="none" xmlns="http://www.w3.org/2000/svg">
			<line x1="140" y1="574.071" x2="88.0711" y2="626" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="139.929" y1="626" x2="88" y2="574.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="460" y1="343.071" x2="408.071" y2="395" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="459.929" y1="395" x2="408" y2="343.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="137" y1="502.071" x2="85.0711" y2="554" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="136.929" y1="554" x2="85" y2="502.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="137" y1="414.071" x2="85.0711" y2="466" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="136.929" y1="466" x2="85" y2="414.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="472" y1="18.0711" x2="420.071" y2="70" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="471.929" y1="70" x2="420" y2="18.0711" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="629" y1="178.071" x2="577.071" y2="230" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="628.929" y1="230" x2="577" y2="178.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="623" y1="98.0711" x2="571.071" y2="150" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="622.929" y1="150" x2="571" y2="98.0711" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="626" y1="15.0711" x2="574.071" y2="67" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="625.929" y1="67" x2="574" y2="15.0711" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="706" y1="15.0711" x2="654.071" y2="67" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="705.929" y1="67" x2="654" y2="15.0711" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="792" y1="15.0711" x2="740.071" y2="67" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="791.929" y1="67" x2="740" y2="15.0711" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="65" y1="891.071" x2="13.0711" y2="943" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="64.9289" y1="943" x2="13" y2="891.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="72" y1="971.071" x2="20.0711" y2="1023" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="71.9289" y1="1023" x2="20" y2="971.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="548" y1="256.071" x2="496.071" y2="308" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="547.929" y1="308" x2="496" y2="256.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="464" y1="421.071" x2="412.071" y2="473" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="463.929" y1="473" x2="412" y2="421.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="59" y1="656.071" x2="7.07107" y2="708" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="58.9289" y1="708" x2="7" y2="656.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="215" y1="330.071" x2="163.071" y2="382" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="214.929" y1="382" x2="163" y2="330.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="218" y1="251.071" x2="166.071" y2="303" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="217.929" y1="303" x2="166" y2="251.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="62" y1="574.071" x2="10.0711" y2="626" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="61.9289" y1="626" x2="10" y2="574.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="218" y1="408.071" x2="166.071" y2="460" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="217.929" y1="460" x2="166" y2="408.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="298" y1="172.071" x2="246.071" y2="224" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="297.929" y1="224" x2="246" y2="172.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="301" y1="93.0711" x2="249.071" y2="145" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="300.929" y1="145" x2="249" y2="93.0711" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="301" y1="250.071" x2="249.071" y2="302" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="300.929" y1="302" x2="249" y2="250.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="383" y1="92.0711" x2="331.071" y2="144" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="382.929" y1="144" x2="331" y2="92.0711" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="386" y1="7.07107" x2="334.071" y2="59" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="385.929" y1="59" x2="334" y2="7.07107" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="549" y1="182.071" x2="497.071" y2="234" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="548.929" y1="234" x2="497" y2="182.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="460" y1="260.071" x2="408.071" y2="312" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="459.929" y1="312" x2="408" y2="260.071" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="173.071" y1="816" x2="225" y2="867.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="225" y1="816.071" x2="173.071" y2="868" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="15.0711" y1="811" x2="67" y2="862.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="67" y1="811.071" x2="15.0711" y2="863" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="93.0711" y1="818" x2="145" y2="869.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="145" y1="818.071" x2="93.0711" y2="870" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="171.071" y1="738" x2="223" y2="789.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="223" y1="738.071" x2="171.071" y2="790" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="253.071" y1="737" x2="305" y2="788.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="305" y1="737.071" x2="253.071" y2="789" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="329.071" y1="587" x2="381" y2="638.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="381" y1="587.071" x2="329.071" y2="639" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="323.071" y1="496" x2="375" y2="547.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="375" y1="496.071" x2="323.071" y2="548" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="323.071" y1="419" x2="375" y2="470.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="375" y1="419.071" x2="323.071" y2="471" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="254.071" y1="655" x2="306" y2="706.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="306" y1="655.071" x2="254.071" y2="707" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="246.071" y1="581" x2="298" y2="632.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="298" y1="581.071" x2="246.071" y2="633" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
		</svg>
		<svg class="stitches__br" viewBox="0 0 1113 1120" fill="none" xmlns="http://www.w3.org/2000/svg">
			<line x1="971.071" y1="1057" x2="1023" y2="1108.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1023" y1="1057.07" x2="971.071" y2="1109" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="970.071" y1="976" x2="1022" y2="1027.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1022" y1="976.071" x2="970.071" y2="1028" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1052.07" y1="979" x2="1104" y2="1030.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1104" y1="979.071" x2="1052.07" y2="1031" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1048.07" y1="808" x2="1100" y2="859.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1100" y1="808.071" x2="1048.07" y2="860" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="888.071" y1="811" x2="940" y2="862.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="940" y1="811.071" x2="888.071" y2="863" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="969.071" y1="806" x2="1021" y2="857.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1021" y1="806.071" x2="969.071" y2="858" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="803.071" y1="810" x2="855" y2="861.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="855" y1="810.071" x2="803.071" y2="862" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="812.071" y1="887" x2="864" y2="938.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="864" y1="887.071" x2="812.071" y2="939" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="818.071" y1="980" x2="870" y2="1031.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="870" y1="980.071" x2="818.071" y2="1032" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="808.071" y1="1056" x2="860" y2="1107.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="860" y1="1056.07" x2="808.071" y2="1108" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="736.071" y1="1056" x2="788" y2="1107.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="788" y1="1056.07" x2="736.071" y2="1108" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="652.071" y1="1055" x2="704" y2="1106.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="704" y1="1055.07" x2="652.071" y2="1107" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1045.07" y1="726" x2="1097" y2="777.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1097" y1="726.071" x2="1045.07" y2="778" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1050.07" y1="653" x2="1102" y2="704.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1102" y1="653.071" x2="1050.07" y2="705" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="484.071" y1="975" x2="536" y2="1026.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="536" y1="975.071" x2="484.071" y2="1027" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="484.071" y1="1049" x2="536" y2="1100.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="536" y1="1049.07" x2="484.071" y2="1101" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="492.071" y1="896" x2="544" y2="947.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="544" y1="896.071" x2="492.071" y2="948" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="576.071" y1="896" x2="628" y2="947.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="628" y1="896.071" x2="576.071" y2="948" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="647.071" y1="819" x2="699" y2="870.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="699" y1="819.071" x2="647.071" y2="871" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="651.071" y1="888" x2="703" y2="939.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="703" y1="888.071" x2="651.071" y2="940" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="647.071" y1="743" x2="699" y2="794.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="699" y1="743.071" x2="647.071" y2="795" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="649.071" y1="652" x2="701" y2="703.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="701" y1="652.071" x2="649.071" y2="704" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="810.071" y1="658" x2="862" y2="709.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="862" y1="658.071" x2="810.071" y2="710" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="897.071" y1="654" x2="949" y2="705.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="949" y1="654.071" x2="897.071" y2="706" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="731.071" y1="658" x2="783" y2="709.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="783" y1="658.071" x2="731.071" y2="710" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="896.071" y1="578" x2="948" y2="629.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="948" y1="578.071" x2="896.071" y2="630" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="897.071" y1="500" x2="949" y2="551.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="949" y1="500.071" x2="897.071" y2="552" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1056.07" y1="493" x2="1108" y2="544.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1108" y1="493.071" x2="1056.07" y2="545" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="970.071" y1="493" x2="1022" y2="544.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1022" y1="493.071" x2="970.071" y2="545" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1050.07" y1="410" x2="1102" y2="461.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1102" y1="410.071" x2="1050.07" y2="462" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1055.07" y1="340" x2="1107" y2="391.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1107" y1="340.071" x2="1055.07" y2="392" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="412.071" y1="1056" x2="464" y2="1107.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="464" y1="1056.07" x2="412.071" y2="1108" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="326.071" y1="1056" x2="378" y2="1107.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="378" y1="1056.07" x2="326.071" y2="1108" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1052.07" y1="7" x2="1104" y2="58.9289" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1104" y1="7.07107" x2="1052.07" y2="59" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1051.07" y1="97" x2="1103" y2="148.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1103" y1="97.0711" x2="1051.07" y2="149" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1055.07" y1="171" x2="1107" y2="222.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1107" y1="171.071" x2="1055.07" y2="223" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="888.071" y1="176" x2="940" y2="227.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="940" y1="176.071" x2="888.071" y2="228" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="975.071" y1="179" x2="1027" y2="230.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="1027" y1="179.071" x2="975.071" y2="231" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="886.071" y1="334" x2="938" y2="385.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="938" y1="334.071" x2="886.071" y2="386" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="886.071" y1="256" x2="938" y2="307.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="938" y1="256.071" x2="886.071" y2="308" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="807.071" y1="331" x2="859" y2="382.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="859" y1="331.071" x2="807.071" y2="383" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="724.071" y1="331" x2="776" y2="382.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="776" y1="331.071" x2="724.071" y2="383" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="733.071" y1="410" x2="785" y2="461.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="785" y1="410.071" x2="733.071" y2="462" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="732.071" y1="500" x2="784" y2="551.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="784" y1="500.071" x2="732.071" y2="552" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="488.071" y1="493" x2="540" y2="544.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="540" y1="493.071" x2="488.071" y2="545" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="487.071" y1="583" x2="539" y2="634.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="539" y1="583.071" x2="487.071" y2="635" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="484.071" y1="648" x2="536" y2="699.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="536" y1="648.071" x2="484.071" y2="700" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="483.071" y1="738" x2="535" y2="789.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="535" y1="738.071" x2="483.071" y2="790" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="653.071" y1="496" x2="705" y2="547.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="705" y1="496.071" x2="653.071" y2="548" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="570.071" y1="496" x2="622" y2="547.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="622" y1="496.071" x2="570.071" y2="548" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="329.071" y1="811" x2="381" y2="862.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="381" y1="811.071" x2="329.071" y2="863" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="415.071" y1="738" x2="467" y2="789.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="467" y1="738.071" x2="415.071" y2="790" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="332.071" y1="738" x2="384" y2="789.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="384" y1="738.071" x2="332.071" y2="790" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="325.071" y1="902" x2="377" y2="953.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="377" y1="902.071" x2="325.071" y2="954" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="170.071" y1="970" x2="222" y2="1021.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="222" y1="970.071" x2="170.071" y2="1022" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="166.071" y1="1061" x2="218" y2="1112.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="218" y1="1061.07" x2="166.071" y2="1113" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="249.071" y1="900" x2="301" y2="951.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="301" y1="900.071" x2="249.071" y2="952" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="166.071" y1="900" x2="218" y2="951.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="218" y1="900.071" x2="166.071" y2="952" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="90.0711" y1="1052" x2="142" y2="1103.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="142" y1="1052.07" x2="90.0711" y2="1104" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="7.07107" y1="1052" x2="59" y2="1103.93" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="59" y1="1052.07" x2="7.07107" y2="1104" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
		</svg>
	{:else}
		<svg class="stitches__tl" viewBox="0 0 288 507" fill="none" xmlns="http://www.w3.org/2000/svg">
			<line x1="7.07107" y1="448" x2="59" y2="499.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="59" y1="448.071" x2="7.07107" y2="500" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="7.07107" y1="376" x2="59" y2="427.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="59" y1="376.071" x2="7.07107" y2="428" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="86.0711" y1="376" x2="138" y2="427.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="138" y1="376.071" x2="86.0711" y2="428" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="79.0711" y1="304" x2="131" y2="355.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="131" y1="304.071" x2="79.0711" y2="356" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="80.0711" y1="217" x2="132" y2="268.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="132" y1="217.071" x2="80.0711" y2="269" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="156.071" y1="80" x2="208" y2="131.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="208" y1="80.0711" x2="156.071" y2="132" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="231.071" y1="73" x2="283" y2="124.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="283" y1="73.0711" x2="231.071" y2="125" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="231.071" y1="7" x2="283" y2="58.9289" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="283" y1="7.07107" x2="231.071" y2="59" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="157.071" y1="220" x2="209" y2="271.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="209" y1="220.071" x2="157.071" y2="272" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="157.071" y1="151" x2="209" y2="202.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="209" y1="151.071" x2="157.071" y2="203" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
		</svg>
		<svg class="stitches__br" viewBox="0 0 376 358" fill="none" xmlns="http://www.w3.org/2000/svg">
			<line x1="234.071" y1="299" x2="286" y2="350.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="286" y1="299.071" x2="234.071" y2="351" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="90.0711" y1="299" x2="142" y2="350.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="142" y1="299.071" x2="90.0711" y2="351" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="246.071" y1="81" x2="298" y2="132.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="298" y1="81.0711" x2="246.071" y2="133" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="314.071" y1="77" x2="366" y2="128.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="366" y1="77.0711" x2="314.071" y2="129" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="319.071" y1="7" x2="371" y2="58.9289" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="371" y1="7.07107" x2="319.071" y2="59" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="90.0711" y1="221" x2="142" y2="272.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="142" y1="221.071" x2="90.0711" y2="273" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="7.07107" y1="299" x2="59" y2="350.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="59" y1="299.071" x2="7.07107" y2="351" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="162.071" y1="152" x2="214" y2="203.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="214" y1="152.071" x2="162.071" y2="204" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="174.071" y1="77" x2="226" y2="128.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="226" y1="77.0711" x2="174.071" y2="129" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="314.071" y1="299" x2="366" y2="350.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="366" y1="299.071" x2="314.071" y2="351" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="315.071" y1="221" x2="367" y2="272.929" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
			<line x1="367" y1="221.071" x2="315.071" y2="273" stroke-width="10" stroke-linecap="round" stroke="currentColor"/>
		</svg>
	{/if}
</div>

<style>
	.stitches {
		/* Phones have no free margins, so the stitches would sit behind the
		   heading, tabs and buttons. Only show them from tablet width up. */
		display: none;
		position: absolute;
		inset: 0;
		z-index: 0;
		overflow: hidden;
		pointer-events: none;
		color: var(--color-stitch);
		opacity: 0.15;
	}

	svg {
		position: absolute;
		display: block;
		height: auto;
	}

	/* Natural sizes 288x507 and 376x358; scaled so both read as one set */
	.stitches__tl {
		top: var(--space-sm);
		left: var(--space-sm);
		width: clamp(80px, 12.5vw, 180px);
	}

	.stitches__br {
		right: var(--space-sm);
		bottom: var(--space-sm);
		width: clamp(104px, 16.5vw, 235px);
	}

	/* Home art is larger (799x1028 and 1113x1120); kept to a similar visual weight */
	/* Until the page has real side margins, the top-left art would sit behind
	   the hero title, so it only appears on wide screens */
	.stitches--home .stitches__tl {
		display: none;
		/* Never wider than the margin beside the 1000px hero column */
		width: min(240px, calc(50vw - 570px));
	}

	@media (min-width: 1440px) {
		.stitches--home .stitches__tl {
			display: block;
		}
	}

	.stitches--home .stitches__br {
		width: clamp(160px, 22vw, 330px);
	}

	@media (min-width: 768px) {
		.stitches {
			display: block;
		}
	}
</style>
