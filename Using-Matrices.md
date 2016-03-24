##Create a Matrix

    //create an instance of R4DMatrix3n-In Column-major format. Preferred method in OpenGL
    R4DEngine::R4DMatrix3n m(2,3,1,
                             4,3,1,
                             5,3,1);

##Adding Matrices

    //create two instance of R4DMatrix3n
    R4DEngine::R4DMatrix3n m(2,3,1,
                             2,1,4,
                             5,3,2);

    R4DEngine::R4DMatrix3n n(5,3,2,
                             2,1,1,
                             5,3,2);

    //add the matrices
    R4DEngine::R4DMatrix3n p=m+n;

##Scalar-Matrix Multiplication

    //create two instance of R4DMatrix3n
    R4DEngine::R4DMatrix3n m(7,6,3,
                             4,2,5,
                             10,6,4);

    //Multiply matrix by sclar 3
    R4DEngine::R4DMatrix3n p=m*3;

##Matrix Multiplication

    //create two instance of R4DMatrix3n
    R4DEngine::R4DMatrix3n m(7,6,3,
                             4,2,5,
                             10,6,4);


    R4DEngine::R4DMatrix3n p(3,2,1,
                             5,3,3,
                             4,2,1);

    //Multiply matrices
    R4DEngine::R4DMatrix3n n=m*p;

##Identity Matrix

    //create an instance of R4DMatrix3n
    R4DEngine::R4DMatrix3n m(7,6,3,
                             4,2,5,
                             10,6,4);


    //make the matrix an identity matrix
    m.setMatrixAsIdentityMatrix();

##Matrix Inverse

    //create an instance of R4DMatrix3n
    R4DEngine::R4DMatrix3n m(2,1,4,
                             3,4,1,
                             2,1,1);

    //get the inverse
    R4DEngine::R4DMatrix3n n=m.getInverseOfMatrix();

##Matrix Transpose

    //create an instance of R4DMatrix3n
    R4DEngine::R4DMatrix3n m(2,1,4,
                             3,4,1,
                             2,1,1);


    //get the transpose
    R4DEngine::R4DMatrix3n n=m.getTransposeOfMatrix();

##Vector Transformation

    //create an instance of R4DMatrix3n
    R4DEngine::R4DMatrix3n m(0,0,0,
                             0,0,-1,
                             0,1,0);


    //create an instance of vector R4DVector3n
    R4DEngine::R4DVector3n v(0,1,0);


    //transform the vector
    R4DEngine::R4DVector3n v1=m*v;
