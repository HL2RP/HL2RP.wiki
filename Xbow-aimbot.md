/* CROSSBOW AIMBOT CODE
			if (nearPlayer != NULL && this != nearPlayer && nearPlayer->IsAlive() && GetActiveWeapon() != NULL && FClassnameIs(GetActiveWeapon(), "weapon_crossbow") && Weapon_Ready())
			{
			ClientPrint(this, HUD_PRINTCENTER, "Rectilinear motion laws have spoken");
			// Horizontal angle trigonometric calculations:
			Vector relativePos = nearPlayer->GetAbsOrigin() - GetAbsOrigin();
			float a = Sqr(relativePos.x) + Sqr(relativePos.y);
			float b = 2 * (relativePos.x * nearPlayer->GetAbsVelocity().x + relativePos.y * nearPlayer->GetAbsVelocity().y);
			float c = Sqr(nearPlayer->GetAbsVelocity().x) + Sqr(nearPlayer->GetAbsVelocity().y) - Sqr(3500); // #define BOLT_AIR_VELOCITY	3500
			float formulaSquareRoot = FastSqrt(pow(b, 2) - 4 * a * c);
			float t = (-b + formulaSquareRoot) / (2 * a);
			if (t < 0)
			{
			t = (-b - formulaSquareRoot) / (2 * a);
			}
			float relativeXProjPos = relativePos.x + nearPlayer->GetAbsVelocity().x * t;
			float relativeYProjPos = relativePos.y + nearPlayer->GetAbsVelocity().y * t;
			float shootQAngleY = RAD2DEG(atan2(relativeYProjPos, relativeXProjPos));

			// Vertical angle calculations:
			float relativeZProjPos = relativePos.z + nearPlayer->GetAbsVelocity().z * 10 * t;
			float relativeHorizontalProjDist = Vector2D(relativeXProjPos, relativeYProjPos).Length();
			float shootQAngleX = -RAD2DEG(atan2(relativeZProjPos, relativeHorizontalProjDist));
			SnapEyeAngles(QAngle(shootQAngleX, shootQAngleY, 0));
			m_nButtons |= (1 << 0);
			}*/