	void BoundsSphere::expand(float const amount)
	{
		m_Radius = Max(m_Radius + amount, 0.0f);
	}

	void BoundsSphere::expandToContain(Point3f const& point)
	{
		/* 
		This is identical to the second pass of the algorithm employed in the construct method.

		    - Determine if point is in sphere. If not,

		    - Find the difference between the distance of the point to the center
		      and the radius of the sphere.

		    - This difference is the distance of how far we must expand the sphere
		      in order to encapsulate the point.

		    - Increase the radius by half of the difference. The sphere is now half-way
		      to being able to encapsulate the point.

		    - Shift the center the final half of the distance towards the point. The
		      point should now be fully enclosed by the sphere.
		*/

		if(!contains(point))
		{
			const Vector3f pointToOldCenter = point - m_Center;
			const float pointToOldCenterDistance = pointToCenter.getLength();

			m_Radius = (m_Radius + pointToOldCenterDistance) * 0.5f;

			const float distanceDifference = pointToOldCenterDistance - m_Radius;

			m_Center = ((m_Center * m_Radius) + (point * distanceDifference)) / pointToOldCenterDistance;
		}
	}

	bool BoundsSphere::contains(Point3f const& point, ContainsResult* result)
	{
		ContainsResult tempResult = ContainsResult::Outside;

		const Vector3f pointToCenter = point - m_Center;

		const float distanceSquared = pointToCenter.dot(pointToCenter);
		const float radiiSquared = m_Radius * m_Radius;

		if(IsEqual<float>(radiiSquared, distanceSquared))
		{
			tempResult = ContainsResult::Intersects;
		}
		else if(distanceSquared < radiiSquared)
		{
			tempResult = ContainsResult::Inside;
		}

		if(result)
		{
			(*result) = tempResult;
		}

		return (tempResult == ContainsResult::Outside) ? false : true;
	}

	bool BoundsSphere::contains(BoundsSphere const& sphere, ContainsResult* result)
	{
		ContainsResult tempResult = ContainsResult::Outside;

		const Vector3f sphereToSphere = sphere.getCenter() - m_Center;

		const float sphereRadius = sphere.getRadius();
		const float sphereRadiusSquared = sphereRadius * sphereRadius;
		const float radiusSquared = m_Radius * m_Radius;
		const float sphereDistanceSquared = sphereToSphere.dot(sphereToSphere);

		if(sphereRadius > m_Radius)
		{
			// Can't possibly be entirely inside, so either intersects or outside
			if(sphereDistanceSquared > sphereRadiusSquared)
			{
				tempResult = ContainsResult::Outside;
			}
			else
			{
				tempResult = ContainsResult::Intersects;
			}
		}
		else
		{
			// Possibility of being inside, outside, or intersecting
			if(sphereDistanceSquared > (sphereRadiusSquared + radiusSquared))
			{
				tempResult = ContainsResult::Outside;
			}
			else if(sphereDistanceSquared >= (radiusSquared - sphereRadiusSquared))
			{
				tempResult = ContainsResult::Intersects;
			}
		}

		if(result)
		{
			(*result) = tempResult;
		}

		return ((*result) == ContainsResult::Outside) ? false : true;
	}