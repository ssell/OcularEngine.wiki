    void ConvexHull2D(std::list<Point2f> points, std::list<Point2f>& hull)
    {
        // Implementation of the QuickHull algorithm as described at:
        // http://www.cse.yorku.ca/~aaw/Hang/quick_hull/Algorithm.html

        // Note: All 'left' and 'right' comparisons are done based on treating
        // the line segment as originating at A and ending at B.

        // Also Note: The QuickHull algorithm typically deals with right sides.
        // But left sides are more intuitive in my head and thus those are used in
        // my implementation. Switching to right-side checking requires reversing
        // the order of line segments and of course checking for whichSide to
        // return Right instead of Left.

        //--------------------------------------------------------------------
        // Find the two end points (x-axis extremes)

        Vector2f minEndpoint;
        Vector2f maxEndpoint;

        float xMin = FLT_MAX;
        float xMax = FLT_MIN;

        for(auto point : points)
        {
            if(point.x < xMin)
            {
                xMin = point.x;
                minEndpoint = point;
            }

            if(point.x > xMax)
            {
                xMax = point.x;
                maxEndpoint = point;
            }
        }

        //--------------------------------------------------------------------
        // Remove the extremes from the point collection and them to our convex hull list

        points.remove(minEndpoint);
        points.remove(maxEndpoint);

        hull.push_back(xMin);
        hull.push_back(xMax);

        const LineSegment2Df segmentAB(minEndpoint, maxEndpoint);
        const LineSegment2Df segmentBA(maxEndpoint, minEndpoint);

        //--------------------------------------------------------------------
        // Split the remaining points into a 'left' and 'right' group

        std::list<Point2f> leftGroup;
        std::list<Point2f> rightGroup;

        leftGroup.reserve(points.size() - 2);
        rightGroup.reserve(points.size() - 2);

        SplitCollection(segment, points, leftGroup, rightGroup);

        //--------------------------------------------------------------------
        // Recursively find all hull points

        FindHull(segmentAB, leftGroup, hull);
        FindHull(segmentBA, rightGroup, hull);
    }

    void SplitCollection(LineSegment2Df const& segment, std::list<Point2f> const& points, std::list<Point2f>& leftGroup, std::list<Point2f>& rightGroup)
    {
        // Since the initial split is always somewhat horizontal we can do a
        // quick heigh comparison. Any points that can not be grouped based
        // solely on their y components will need additional calculations.

        Vector2f highPoint = segment.getA();
        Vector2f lowPoint  = segment.getB();

        if(highPoint.y < lowPoint.y)
        {
            highPoint = segment.getB();
            lowPoint = segment.getA();
        }

        for(auto point : points)
        {
            if(point.y > highPoint)
            {
                // If a point is higher than our highest endpoint, then it is clearly on the left side
                leftGroup.push_back(point);
            }
            else if(point.y < lowPoint)
            {
                // If a point is lower than our lowest endpoint, then it is clearly on the right side
                rightGroup.push_back(point);
            }
            else
            {
                if(segment.whichSide(point) == Left)
                {
                    leftGroup.push_back(point);
                }
                else
                {
                    rightGroup.push_back(point);
                }
            }
        }
    }

    void FindHull(LineSegment2Df const& segment, std::list<Point2f>& points, std::list<Point2f>& hull)
    {
        if(points.size() > 0)
        {
            //----------------------------------------------------------------
            // Find the point that lies farthest from our segment

            float distance = 0.0f;
            float maxDistance = FLT_MIN;

            Vector2f maxPoint;

            for(auto point : points)
            {
                distance = segment.getDistanceTo(point);

                if(distance > maxDistance)
                {
                    maxDistance = distance;
                    maxPoint = point;
                }
            }

            points.remove(maxPoint);
            hull.push_back(maxPoint);

            //----------------------------------------------------------------
            // Our three points (Endpoint A, Max Point, EndpointB) now form a triangle.
            // Any points outside of this triangle could be part of the hull, while
            // any points inside of it can not.
        }
    }