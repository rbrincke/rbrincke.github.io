<template>
    <Article :article="article">
        <p>
            Constrained optimization often has us maximize a function <Equation>f(x,y)</Equation> with a constraint
            <Equation>g(x,y)=c</Equation>. Any point <Equation>(x,y)</Equation> for which <Equation>g(x,y)</Equation> equals
             <Equation>c</Equation> is a feasible point. We are taught to solve these problems using the Lagrangian <Equation>\mathcal{L}(x,y,\lambda)=f(x,y)-\lambda\bigl(g(x,y)-c\bigr)</Equation>.
        </p>

        <p>
            Why does this find the optimum?
        </p>

        <p>
            Take any point <b>on</b> the constraint curve: we are allowed to move and attempt to find improved values of <Equation>f</Equation>.
            The tangent at that point gives the direction you can move, at least for a very small step,
            while staying on the constraint. If moving along that tangent increases <Equation>f</Equation>, you
            have not reached a maximum yet. We have reached an optimum when there are no legal moves left that improve
            <Equation>f</Equation>.
        </p>

        <p>
            Take <Equation>f(x,y)=3x+4y</Equation> and constrain it to the circle <Equation>g(x,y)=x^2+y^2=25</Equation>.
            The visualization below shows <Equation>g</Equation> and its tangent in blue and <Equation>f</Equation> and its 
            tangent in pink. The light pink lines are level curves of <Equation>f(x, y)=k</Equation> for different values of <Equation>k</Equation>.
        </p>

        <p>
            Equally, we can look at the level curves of <Equation>f(x, y)=k</Equation> for different values of <Equation>k</Equation>.
            Its tangent tells us which direction keeps <Equation>f</Equation> constant.
        </p>

        <LevelCurves />

        <p>
            At the starting point <Equation>(x,y)=(0,5)</Equation>, note how the blue tangent to the constraint 
            <b>crosses</b> the pink tangent. Recall that the blue tangent represents our legal moves and the pink tangent the direction in which the
            objective function stays the same. Our allowed moves are <b>not</b> parallel to the pink tangent: there are possible moves along the constraint 
            that lead to a different value of <Equation>f</Equation>! You can indeed see that there are light pink contour lines on the circle with higher values of <Equation>k</Equation> 
            than the starting point.
        </p>

        <p>
            Another way to make this apparent is by decomposing the (unit) vector tangent to the constraint <Equation>\mathbf{t}_g</Equation> into 
            components along the pink tangent (unit) vector <Equation>\mathbf{t}_f</Equation> and along the vector <Equation>\nabla f</Equation> perpendicular to it.
            This form of <Equation>\mathbf{t}_g = \alpha_1 \nabla f + \alpha_2 \mathbf{t}_f</Equation> shows that our moves constitute a combination
            of one component that improves <Equation>f</Equation> and another that does not. This decomposition is shown on the bottom right.
        </p>

        <p>
            The visualization is interactive. Try different points on the circle to see how the value of <Equation>f</Equation> changes. At the optimum,
            the lines are parallel, and <Equation>\alpha_1</Equation> equals <Equation>0</Equation>.<note>The optimum is not the only point where this is true. Can you find the other one?</note>
        </p>

        <h2>Partial derivatives and the Lagrange multiplier</h2>

        <p>
            How do we find these parallel lines mathematically?
        </p>
        <p>
            In practice, we don't. We instead find the vectors perpendicular to them. These gradients <Equation>\nabla f</Equation> and <Equation>\nabla g</Equation> are vectors that point in the direction of steepest 
            increase of <Equation>f</Equation> and <Equation>g</Equation> and are called <Equation>f</Equation> and <Equation>g</Equation>'s <b>normal</b> vectors.
        </p>

        <p>
            You find the normals by taking the partial derivatives of <Equation>f</Equation> and <Equation>g</Equation> with respect to <Equation>x</Equation> and <Equation>y</Equation>.
        </p>

        <p>
            For our example, we have <Equation>f(x,y)=3x+4y</Equation> and <Equation>g(x,y)=x^2+y^2</Equation>.
            Substituting their partial derivatives directly into the gradient vectors gives:
        </p>

        <Equation class="indent">
            \nabla f(x,y) = \begin{bmatrix} \frac{\partial f}{\partial x} \\[0.35em] \frac{\partial f}{\partial y} \end{bmatrix} = \begin{bmatrix} \vphantom{\frac{\partial f}{\partial x}}3 \\[0.35em] \vphantom{\frac{\partial f}{\partial x}}4 \end{bmatrix}
        </Equation>
        <Equation class="indent">
            \nabla g(x,y) = \begin{bmatrix} \frac{\partial g}{\partial x} \\[0.35em] \frac{\partial g}{\partial y} \end{bmatrix} = \begin{bmatrix} \vphantom{\frac{\partial g}{\partial x}}2x \\[0.35em] \vphantom{\frac{\partial g}{\partial x}}2y \end{bmatrix}
        </Equation>

        <p>
            The normals are shown in the visualization as vectors. Each normal is perpendicular to its corresponding tangent.
            You can convert between them using a 90-degree rotation.
        </p>

        <p>
            Just like the optimum occurs when the tangents are parallel, it also occurs when the normals are parallel.
        </p>

        <p>
            Two vectors are parallel if one is a scalar multiple of the other:
        </p>

        <Equation class="indent">
            \nabla f(x,y) = \lambda \nabla g(x,y)\\
        </Equation>

        For the optimum <Equation>(x,y) = (3, 4)</Equation>:

        <Equation class="indent">
            \begin{bmatrix} 3 \\[0.35em] 4 \end{bmatrix} = \frac{1}{2} \begin{bmatrix} 6 \\[0.35em] 8 \end{bmatrix}
        </Equation>

        <p>
            The scalar <Equation>\lambda = \frac{1}{2}</Equation> is called the <b>Lagrange multiplier</b>.<note>It is also a measure of how much the optimum value of <Equation>f</Equation> changes when we change the constraint level <Equation>c</Equation>.</note>
        </p>

        <h2>The Lagrangian</h2>

        <p>
            Any legal move follows the blue tangent <Equation>\mathbf{t}_g</Equation> that stays on <Equation>g(x,y)=c</Equation>.
            The normal <Equation>\nabla g</Equation> is perpendicular to the tangent <Equation>\mathbf{t}_g</Equation>, so its dot product with the tangent is zero: <Equation>\nabla g\cdot\mathbf{t}_g=0</Equation>.
            But at the optimum, <Equation>\nabla f</Equation> is parallel to the normal <Equation>\nabla g</Equation>, and therefore perpendicular to the tangent <Equation>\mathbf{t}_g</Equation> too: <Equation>\nabla f\cdot\mathbf{t}_g=0</Equation>.
        </p>

        <p>
            The two gradients are perpendicular to the same tangent and parallel to each other at the optimum.
            Of course, the point must still lie on the constraint <Equation>g(x,y)=c</Equation>.
            The Lagrangian conveniently packages all of this up in a single function:
        </p>

        <Equation class="indent">
            \mathcal{L}(x,y,\lambda)=f(x,y)-\lambda\bigl(g(x,y)-c\bigr)
        </Equation>

        <p>
            On feasible points, <Equation>g-c=0</Equation>, so <Equation>\mathcal{L}=f</Equation>.
            The Lagrangian is the objective function minus a penalty term that is zero on all feasible points.
        </p>
        
        <p>
            For our example:
        </p>

        <Equation class="indent">
            \mathcal{L}(x,y,\lambda)=3x+4y-\lambda(x^2+y^2-25)
        </Equation>

        This produces the partial derivatives:

        <Equation class="indent">
            \begin{aligned}
            \frac{\partial\mathcal{L}}{\partial x}=3-2\lambda x &= 0 \\
            \frac{\partial\mathcal{L}}{\partial y}=4-2\lambda y &= 0 \\
            \frac{\partial\mathcal{L}}{\partial\lambda}=-(x^2+y^2-25) &= 0
            \end{aligned}
        </Equation>

        <p>
            The last equation just restates the constraint <Equation>g(x,y)=c</Equation>.
            The first two equations become clearer after first moving the negative terms to the other side and then presenting these in vector form:
        </p>

        <Equation class="indent">
            \nabla f(x,y) = \begin{bmatrix} 3 \\ 4 \end{bmatrix}
            = \lambda \begin{bmatrix} 2x \\ 2y \end{bmatrix}
            = \lambda\nabla g(x,y)
        </Equation>

        <p>
            This is exactly what we had in the previous section: the pink and blue normals are parallel at the optimum.
        </p>

        <p>
            A solution to these equations therefore ensures that the point lies on the constraint and that the normals are parallel.
            Of course, we still need to find all such points.
        </p>

        <p>
            Solving the Lagrangian produces the candidates <Equation>(x,y)=(3,4)</Equation> with
            <Equation>\lambda=\frac{1}{2}</Equation> and <Equation>(x,y)=(-3,-4)</Equation> with
            <Equation>\lambda=-\frac{1}{2}</Equation>. All that is left is plugging these points into <Equation>f</Equation> to 
            see <Equation>(x,y)=(3,4)</Equation> gives the maximum value of <Equation>25</Equation> and <Equation>(x,y)=(-3,-4)</Equation> gives 
            the minimum value of <Equation>-25</Equation>.
        </p>
    </Article>
</template>

<script setup lang="ts">
import Article from '@/components/article.vue';
import Equation from '@/components/Equation.vue';
import { type ArticleHeader } from '@/components/header';
import { ref } from 'vue';
import { articles } from '@/articles/list';
import note from '@/components/note.vue';
import LevelCurves from './constrained-optimization/level-curves.vue';

const article = ref<ArticleHeader>(articles['constrained-optimization']!);
</script>
