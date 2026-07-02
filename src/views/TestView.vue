<template>
    <main>
        <div class="github-list">

            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
            </div>

            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="flow-line"></div>
                </div>
            </div>

            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
            </div>

            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="flow-line"></div>
                </div>
                <div class="flow-line-container">
                    <div class="flow-line right"></div>
                </div>
            </div>

            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="dot"></div>                
                </div>
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
            </div>

            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="flow-line"></div>
                </div>
                <div class="flow-line-container">
                    <div class="flow-line"></div>
                </div>
                <div class="flow-line-container">
                    <div class="flow-line right"></div>
                </div>
            </div>
            
            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
            </div>
            
            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="flow-line"></div>
                </div>
                <div class="flow-line-container">
                    <div class="flow-line"></div>
                </div>
                <div class="flow-line-container">
                    <div class="flow-line"></div>
                </div>
            </div>
            
            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
            </div>

            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="flow-line"></div>
                </div>
                <div class="flow-line-container">
                    <div class="flow-line"></div>
                </div>
                <div class="flow-line-container">
                    <div class="flow-line left"></div>
                </div>
            </div>
            
            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
            </div>
            
            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="flow-line"></div>
                </div>
                <div class="flow-line-container">
                    <div class="flow-line"></div>
                </div>
            </div>

            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
            </div>

            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="flow-line"></div>
                </div>
                <div class="flow-line-container">
                    <div class="flow-line left"></div>
                </div>
            </div>

            <div class="flow-line-container">
                <div class="flow-line-container">
                    <div class="dot"></div>
                </div>
            </div>
        </div>
    </main>
</template>

<script>
async function LoadCommits() {

}
</script>

<style scoped>
main {
    height: 100%;
}

.github-list {
    display: flex;
    flex-direction: column;
    justify-content: start;
    align-items: start;
    background-color: var(--primary);
    width: fit-content;
    height: 100%;
}

.flow-line-container {
    display: flex;
    flex-direction: row;
    min-width: 44px;
}

.flow-line {
    width: 4px;
    height: 40px;
    border-radius: 2px;
    margin-left: 20px;
    background-color: var(--highlight);
}

.dot {
    /*
    width: 16px;
    height: 16px;
    border: 4px solid var(--highlight);
    background-color: var(--highlight);
    border-radius: 0%;
    */

    
    width: 14px;
    height: 14px;
    border: 5px solid var(--highlight);
    background-color: transparent;
    border-radius: 35%;
    

    margin: 10px;

    clip-path: polygon(
        30% 0%, 70% 0%,
        100% 30%, 100% 70%,
        70% 100%, 30% 100%,
        0% 70%, 0% 30%
    );
}

.right {
    margin-left: 0px;
    width: 4.5px;
    transform: rotateZ(-27.65deg);
}

.left {
    margin-left: 0px;
    width: 4.5px;
    transform: rotateZ(27.65deg);
}
</style>
