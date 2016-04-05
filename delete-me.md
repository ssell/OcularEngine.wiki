    /**
     * Copyright 2014-2016 Steven T Sell (ssell@ocularinteractive.com)
     *
     * Licensed under the Apache License, Version 2.0 (the "License");
     * you may not use this file except in compliance with the License.
     * You may obtain a copy of the License at
     *
     *    http://www.apache.org/licenses/LICENSE-2.0
     *
     * Unless required by applicable law or agreed to in writing, software
     * distributed under the License is distributed on an "AS IS" BASIS,
     * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
     * See the License for the specific language governing permissions and
     * limitations under the License.
     */

    #include "Graphics/Mesh/MeshMissing.hpp"

    //------------------------------------------------------------------------------------------

    namespace Ocular
    {
        namespace Graphics
        {
            //----------------------------------------------------------------------------------
            // CONSTRUCTORS
            //----------------------------------------------------------------------------------

            MeshMissing::MeshMissing()
                : Mesh()
            {
                this->setName("Missing");
                this->setMappingName("Missing");

                buildVertexBuffer();
                buildIndexBuffer();
            }

            MeshMissing::~MeshMissing()
            {

            }

            //----------------------------------------------------------------------------------
            // PUBLIC METHODS
            //----------------------------------------------------------------------------------

            bool MeshMissing::bind()
            {
                return true;
            }

            void MeshMissing::unbind()
            {

            }

            void MeshMissing::unload()
            {

            }

            //----------------------------------------------------------------------------------
            // PROTECTED METHODS
            //----------------------------------------------------------------------------------

            void MeshMissing::buildVertexBuffer()
            {
                Vertex vertices[8] =
                {
                    Vertex(Math::Vector3f(-0.5f, 0.0f,  0.5f)),
                    Vertex(Math::Vector3f( 0.0f, 0.0f,  0.5f)),
                    Vertex(Math::Vector3f( 0.0f, 1.0f,  0.5f)),
                    Vertex(Math::Vertex3f(-0.5f, 1.0f,  0.5f)),
                    Vertex(Math::Vector3f(-0.5f, 0.0f, -0.5f)),
                    Vertex(Math::Vector3f( 0.5f, 0.0f, -0.5f)),
                    Vertex(Math::Vector3f( 0.5f, 1.0f, -0.5f)),
                    Vertex(Math::Vector3f(-0.5f, 1.0f, -0.5f))
                };


                m_VertexBuffer = OcularGraphics->createVertexBuffer();

                if(m_VertexBuffer)
                {
                    m_VertexBuffer->addVertices(vertices, 8);
                    m_VertexBuffer->build();
                }
            }

            void MeshMissing::buildIndexBuffer()
            {
                uint32_t indices[36] =
                {
                    0, 1, 2, 2, 3, 0,
                    4, 0, 3, 3, 6, 4,
                    5, 4, 6, 6, 7, 5,
                    1, 5, 7, 7, 2, 1,
                    3, 2, 7, 7, 6, 3,
                    1, 0, 4, 4, 5, 1
                };

                m_IndexBuffer = OcularGraphics->createIndexBuffer();

                if(m_IndexBuffer)
                {
                    m_IndexBuffer->addIndices(indices, 36);
                    m_IndexBuffer->build();
                }
            }

            //----------------------------------------------------------------------------------
            // PRIVATE METHODS
            //----------------------------------------------------------------------------------
        }
    }