### Vertex Stuff

	/**
	 * \enum Semantic
	 *
	 * List of possible semantics available to set for a vertex.
	 *
	 * With DirectX, a Semantic:Index (see Vertex) pairing is handled in
	 * a straight-forward manner as one would expect. Example:
	 *
	 * <table>
	 *     <tr>
	 *         <th>Semantic</th>
	 *         <th>Index</th>
	 *         <th>DX Semantic</th>
	 *     </tr>
	 *     <tr>
	 *         <td>Position</td>
	 *         <td>0</td>
	 *         <td>POSITION0</td>
	 *     </tr>
	 *     <tr>
	 *         <td>TexCoord</td>
	 *         <td>3</td>
	 *         <td>TEXCOORD3</td>
	 *     </tr>
	 * </table>
	 *
	 * However, GLSL has no concept of Semantics and thus the 
	 * binding of vertex values to the shader is handled differently.
	 *
	 * \todo Figure out how to do this for GL
	 */
	enum class Semantic : uint8_t
	{
		Position = 0,
		Normal,
		Color,
		BlendWeight,
		TexCoord,
		Tangent,
		Binormal
	};

	bool IsSupported(Semantic semantic);

	struct VertexComponent
	{
		Vector4f value;
		Semantic type;
		uint32_t index;
	};

	/**
	 * \class Vertex
	 *
	 * Base representation of a Vertex. A vertex contains a multitude of information
	 * including spatial position, normal, texture coordinates, etc.
	 *
	 * Aside from the default components, such as position, additional data may be
	 * added to the Vertex. For example, an additional color (aside from diffuse or
	 * specular) be added:
	 *
	 *     Color green(0.0f, 1.0f, 0.0f, 1.0f);
	 *     vertex.setValue(green, Semantic::Color, 2);
	 *
	 * The following default component mappings already exist:
	 *
	 *     Position:0 -> vertex.position
	 *     Normal:0   -> vertex.normal
	 *     Color:0    -> vertex.diffuse
	 *     Color:1    -> vertex.specular
	 *     TexCoord:0 -> vertex.texCoord
	 */
	class Vertex
	{
	public:

		Vertex();
		~Vertex();

		/**
		 * Sets the value of the semantic:index mapping.
		 *
		 * \param[in] value    Value to set for the semantic:index. This value's components will
		 *                     be automatically scaled to match what the graphics API expects. For
		 *                     example, DirectX 11 expects blend weights to be provided as single
		 *                     floats. So only the value's first component will be used and the 
		 *                     rest is discarded.
		 * \param[in] semantic Which semantic to associate the value with.
		 * \param[in] index    Which index of the semantic to associate the value with. 
		 *                     This must be on the range of [0, MAX_SEMANTIC_DEPTH - 1].
		 */
		void setValue(Vector4f const& value, Semantic semantic, uint32_t index);

		/**
		 * Retrieves the value for the given semantic:index mapping.
		 *
		 * \param[out] value
		 * \param[in]  semantic
		 * \param[in]  index    Must be on the range of [0, MAX_SEMANTIC_DEPTH - 1].
		 */
		void getValue(Vector4f& value, Semantic semantic, uint32_t index);

		/**
		 * Removes the mapping at semantic:index. 
		 *
		 * \param[in] semantic
		 * \param[in] index
		 */
		void clearValue(Semantic semantic, uint32_t index);

		Vector3f position;   ///< Spatial position of the vertex. Mapped to [Position][0]
		Vector3f normal;     ///< Normal vector of the vertex. Mapped to [Normal][0]
		Vector4f diffuse;    ///< Diffuse color of the vertex. Mapped to [Color][0]
		Vector4f specular;   ///< Specular color of the vertex. Mapped to [Color][1]
		Vector2f texCoord;   ///< Texture coordinate of the vertex. Mapped to [TexCoord][0]

	protected:

	private:

		VertexComponent* additional;
	};

### Half-Edge Structs

	/**
	 * Collection of data structures required to implement Half-Edge meshes.
	 *
	 * The Half-Edge mesh is a popular, convenient, and well-suited solution
	 * to many geometric problems. One example use-case in Ocular is the 
	 * creation of Convex Hulls.
	 *
	 * Implementation of Half-Edge is partly based on the following sources:
	 *
	 * http://www.openmesh.org/Documentation/OpenMesh-Doc-Latest/a00016.html
	 * http://www.flipcode.com/archives/The_Half-Edge_Data_Structure.shtml
	 */

	namespace Ocular
	{
		namespace Geometry
		{
			struct HEVertex;
			struct HEEdge;
			struct HEFace;

			/**
			 * \class HEVertex
			 *
			 * Implementation of a vertex for the Half-Edge mesh system.
			 */
			struct HEVertex
			{
				HEEdge* edge;        ///< One of the half-edges that starts at this vertex.
				Vertex* vertex;      ///< The base vertex.
			};

			/**
			 * \class HEEdge
			 *
			 * Implementation of a half-edge for the Half-Edge mesh system.
			 */
			struct HEEdge
			{
				HEVertex* from;      ///< The vertex this half-edge originates from.
				HEVertex* to;        ///< The vertex this half-edge points to.

				HEFace*   face;      ///< The face this half-edge belongs to.
				
				HEEdge*   next;      ///< The next half-edge in this face (counter-clockwise).
				HEEdge*   prev;      ///< The previous half-edge in this face (counter-clockwise).
				HEEdge*   opposite;  ///< The opposite half-edge (starts at 'to' and points to 'from').
			};

			/**
			 * \class HEFace
			 *
			 * Implementation of a face for the Half-Edge mesh system.
			 */
			struct HEFace
			{
				HEEdge* edge;        ///< One of the half-edges that bounds this face.
			};
		}
	}