<script setup lang="ts">
import Button from '@/components/ui/button/Button.vue';
import Input from '@/components/ui/input/Input.vue';
import Label from '@/components/ui/label/Label.vue';
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import { Head } from '@inertiajs/vue3';

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Create a Product',
        href: '/products/create',
    },
];
</script>

<template>
    <Head title="Create a Product" />

    <AppLayout :breadcrumbs="breadcrumbs">
        <div class="p-4">
            <form action="">
                <div class="space-y-2">
                    <Label for="Product name">Name</Label>
                    <Input type="text" placeholder="name"/>
                </div>
                <div class="space-y-2">
                    <Label for="Product price">Price</Label>
                    <Input type="number" placeholder="price"/>
                </div>
                <div class="space-y-2">
                    <Label for="Product description">Description</Label>
                    <Input type="text" placeholder="description"/>
                </div>
                <Button type="submit">Add a Product</Button>
            </form>
        </div>
    </AppLayout>
</template>
