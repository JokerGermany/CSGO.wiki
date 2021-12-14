<h1> Befehle</h1>
<table style="width: 100%;">
	<thead>
		<tr>
			<th>Befehl</th>
			<th>Bemerkung</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>mp_freezetime</td>
			<td>Zeit vor dem Kaufen in dem sich der Spieler nicht bewegen, aber z.B. kaufen kann</td>
		</tr>
		<tr>
			<td>mp_free_armor</td>
			<td>Armor automatisch bei Rundenbeginn<br>0 - Aus<br>1 - Kevlar<br>2 - Kevlar + Helmet</td>
					</tr>
					<tr>
						<td>mp_round_restart_delay</td>
						<td>Wie lange man nach Rundenende noch rumrennen kann ;)
						</tr>
						<tr>
							<td>mp_respawn_immunitytime</td>
							<td>Wie lange man nach respawn unbesiegbar ist. Kann sinnvoll auf DM Karten sein, bei denen man ohne Deckung leider direkt gegenüber spawnt...<br>Achtung:<br>1. Überschneidet sich mit mp_freezetime<br>2. Hat unfaire Effekte. (Am besten verstecken bis Effekt vorüber ist ;) </td>
									</tr>
									<tr>
										<td>bot_kick</td>
										<td>Bots kicken</td>
									</tr>
									<tr>
										<td>mp_restartgame</td>
										<td>Game Neustarten, zahl dahinter sind die Sekunden bis Neustart.<br>Setzt NICHT die Servereinstellungen zurück!</td>
										</tr>
										<tr>
											<td>Coaching</td>
											<td>sv_coaching_enabled 1</td>
										</tr>
									</tbody>
								</table>
								<p>
									<br/>
									<p>
										<span style="font-size: 26px;">Training</span>
									</p>
									<table style="width: 100%;">
										<thead>
											<tr>
												<th>Befehl</th>
												<th>Bemerkung</th>
											</tr>
										</thead>
										<tbody>
											<tr>
												<td>mp_autoteambalance</td>
												<td>Nach einer Runde gleich viele Leute auf einer Seite zu haben.</td>
											</tr>
											<tr>
												<td>mp_limitteams 0</td>
												<td>Leute können joinen wo sie wollen.</td>
											</tr>
											<tr>
												<td>mp_teammates_are_enemies</td>
												<td>Free for All (Interessant im DM)</td>
											</tr>
											<tr>
												<td>mp_damage_headshot_only</td>
												<td>Nur Headshots machen Schaden</td>
											</tr>
											<tr>
												<td>mp_roundtime_* ( * = defuse / deployment / hostage )</td>
												<td>Länge einer einzelnen Runde</td>
											</tr>
											<tr>
												<td>sv_infinite_ammo</td>
												<td>unbegrenzte Munition</td>
											</tr>
											<tr>
												<td>mp_damage_vampiric_amount</td>
												<td>Der am Gegner gemachte Schaden wird "zurückgewonnen"</td>
											</tr>
											<tr>
												<td>mp_weapon_self_inflict_amount</td>
												<td>Geht ein Schuss daneben, verletzt man sich selbst. (bis auf 1hp runter)<br>Ich empfehle einen Wert wie 0.25 oder kleiner.</td>
												</tr>
												<tr>
													<td>sv_showimpacts</td>
													<td>Einschüsse anzeigen</td>
												</tr>
												<tr>
													<td>sv_regeneration_force_on</td>
													<td>Regeneriert Leben</td>
												</tr>
												<tr>
													<td>cl_grenadepreview</td>
													<td>Zeigt zu erwartende Flugbahn von Nades (sv_cheats benötigt!)</td>
												</tr>
												<tr>
													<td>sv_grenade_trajectory</td>
													<td>Zeigt Flugbahn nach werfen der Nades an (sv_cheats benötigt!)</td>
												</tr>
												<tr>
													<td>sv_showimpacts_penetration</td>
													<td>Zeigt Details zum Schuss an:<br>Durch welches Material, wie lang war der Schuss usw.</td>
													</tr>
													<tr>
														<td>bot_zombie</td>
														<td>Bots bleiben bei Rundenstart einfach stehen (sv_cheats benötigt!)</td>
													</tr>
													<tr>
														<td>mp_humanteam</td>
														<td>any / ct / t - Wo dürfen "Menschen" joinen</td>
													</tr>
												</tbody>
											</table>
											<p>
												<br/>
												<p>
													<span style="font-size: 26px;">Sonstiges</span>
												</p>
												<table style="width: 100%;">
													<thead>
														<tr>
															<th>Befehl</th>
															<th>Bemerkung</th>
														</tr>
													</thead>
													<tbody>
														<tr>
															<td>mp_teammates_are_enemies 0/1</td>
															<td>Jeder gegen Jeden ;)</td>
														</tr>
														<tr>
															<td>mp_randomspawn 0/1</td>
															<td>Zufälliger Spawnpunkt.</td>
														</tr>
													</tbody>
												</table>